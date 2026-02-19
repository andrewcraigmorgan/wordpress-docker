# Square Integration Go-Live Guide

This document outlines the process for migrating the Raith Rovers WooCommerce store from the current Bleep (Epos Now) + Stripe payment setup to Square for both product management and payment processing.

## Environment Architecture

```
                    ┌─────────────────┐
                    │  Local Dev      │
                    │  (Docker)       │
                    │  /home/andrew/  │
                    │  raith/         │
                    └────────┬────────┘
                             │ git push staging
                             ▼
          ┌──────────────────────────────────────┐
          │  Remote Staging (mtcdevserver6.com)   │
          │  public_client                        │
          │  For testing/development              │
          └──────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────┐
    │           Main Server (/home2/starait/)                 │
    │                                                         │
    │  ┌─────────────────────┐    ┌─────────────────────┐     │
    │  │   Main Staging      │ ──►│   Production        │     │
    │  │   public_client     │    │   public_html       │     │
    │  │                     │    │                     │     │
    │  │   ✓ Square Active   │    │   ✗ Bleep/Stripe    │     │
    │  │   ✓ Testing Done    │    │   (Current Live)    │     │
    │  └─────────────────────┘    └─────────────────────┘     │
    │                                                         │
    │         git push origin ──────────────────►             │
    │         (public_client → public_html)                   │
    └─────────────────────────────────────────────────────────┘
```

## Current State

| Environment | Directory | Plugins Active | Status |
|-------------|-----------|----------------|--------|
| **Main Staging** | `public_client` | WooCommerce Square | ✓ Configured & Testing |
| **Production** | `public_html` | Bleep + Stripe | Current Live Site |

Both directories are on the same server, and `origin` remote in git points from `public_client` to `public_html`.

## Pre-Migration Checklist

Before going live:

- [ ] Square account fully verified for production payments
- [ ] Products imported and tested on main staging (`public_client`)
- [ ] Test payments completed on staging
- [ ] Stock sync verified between Square and staging
- [ ] Backup of production database created
- [ ] Backup of production plugins directory created
- [ ] Low-traffic time window identified for go-live
- [ ] Rollback procedure reviewed

## Go-Live Process

### Overview

Since Square is already configured on main staging (`public_client`) on the same server as production (`public_html`), the go-live involves:

1. **Sync the database** from staging to production (brings Square products/settings)
2. **Push code** from staging to production (brings Square plugin)
3. **Reconfigure Square connection** for production account (if different credentials)
4. **Disable old plugins** on production

### Step 1: Create Production Backups

SSH to the main server:

```bash
ssh starait@<main-server>
cd ~/public_html

# Backup production database
wp db export ../backups/pre_square_db_$(date +%Y%m%d_%H%M%S).sql

# Backup production plugins
tar -czf ../backups/pre_square_plugins_$(date +%Y%m%d_%H%M%S).tar.gz wp-content/plugins/

# Backup production uploads (optional, large)
# tar -czf ../backups/pre_square_uploads_$(date +%Y%m%d_%H%M%S).tar.gz wp-content/uploads/
```

### Step 2: Push Code from Staging to Production

From the main staging directory:

```bash
cd ~/public_client

# Ensure staging is up to date
git status

# Push to production (origin = public_html)
git push origin master
```

This pushes the Square plugin files to production.

**Alternative: rsync plugins only**

If you prefer not to push all changes:

```bash
# Copy just the Square plugin
rsync -avz ~/public_client/wp-content/plugins/woocommerce-square/ ~/public_html/wp-content/plugins/woocommerce-square/
```

### Step 3: Sync Database (Products & Settings)

**Option A: Full Database Sync (Recommended if Replacing All Products)**

```bash
cd ~/public_client

# Export staging database
wp db export ../staging_square_db.sql

# Import to production (overwrites production data!)
cd ~/public_html
wp db import ../staging_square_db.sql

# Update URLs if domains differ
wp search-replace "staging-url.com" "production-url.com" --all-tables
```

**WARNING**: This replaces production orders, customers, and settings. Only use if you want a complete replacement or the sites are in sync.

**Option B: Selective Migration (Recommended for Active Store)**

If production has active orders/customers you need to keep:

1. Export only products from staging:
```bash
cd ~/public_client
wp export --post_type=product --filename_format=square_products.xml
```

2. Import to production:
```bash
cd ~/public_html
wp import square_products.xml --authors=skip
```

3. Copy Square plugin settings manually or via WP-CLI:
```bash
# Copy Square-specific options
wp option get wc_square_settings --format=json > square_settings.json
cd ~/public_html
wp option update wc_square_settings "$(cat ../public_client/square_settings.json)" --format=json
```

### Step 4: Configure Square on Production

**Important**: If staging uses a sandbox/test Square account and production needs a live Square account, you must reconnect:

1. Go to **WooCommerce > Settings > Payments > Square** on production
2. Click "Disconnect" (if connected to staging account)
3. Click "Connect with Square"
4. Log into your **production** Square account
5. Authorize the connection
6. Select the correct Location

**If using the same Square account for staging and production**: The connection may transfer with the database, but verify it's working.

### Step 5: Disable Old Plugins on Production

```bash
cd ~/public_html

# Disable Bleep/Epos Now integration
wp plugin deactivate MtcWooBleepIntegration

# Disable Stripe gateway
wp plugin deactivate woocommerce-gateway-stripe

# Verify Square is active
wp plugin activate woocommerce-square
```

**Note**: Keep old plugins installed but deactivated for easy rollback.

### Step 6: Clean Up Old Products (If Needed)

If you imported fresh Square products and want to remove old Bleep products:

```bash
cd ~/public_html

# List products without Square sync
wp post list --post_type=product --meta_key=_square_item_id --meta_compare='NOT EXISTS' --format=table

# Delete them (CAREFUL - verify list first!)
wp post delete $(wp post list --post_type=product --meta_key=_square_item_id --meta_compare='NOT EXISTS' --format=ids) --force
```

Or use the **Delete All Products** plugin with filters (already installed).

### Step 7: Clear Caches

```bash
cd ~/public_html

# Flush WordPress caches
wp cache flush
wp rewrite flush

# If WP Rocket is installed
wp rocket clean --confirm 2>/dev/null || true

# Clear any server-level cache (e.g., LiteSpeed, Varnish)
```

### Step 8: Verify Go-Live

1. **Test a real purchase** - Use a real card, refund immediately after
2. **Check Square Dashboard** - Verify the transaction appears
3. **Test stock sync** - Change inventory in Square, verify it updates on site
4. **Review checkout flow** - Walk through as a customer
5. **Check admin functions** - Verify order processing works

## Post-Migration Tasks

### Day 1

- [ ] Monitor Square Dashboard for payment errors
- [ ] Verify order sync between WooCommerce and Square
- [ ] Test refund process
- [ ] Check for customer-reported issues

### Week 1

- [ ] Review all failed transactions
- [ ] Verify inventory accuracy
- [ ] Check any scheduled tasks/cron jobs work
- [ ] Remove "Delete All Products" plugin if done

### Month 1+

- [ ] Delete old plugins (Bleep, Stripe) once confirmed stable
- [ ] Update any internal documentation
- [ ] Review Square vs Stripe fee comparison

## Rollback Procedure

If critical issues arise:

### Step 1: Restore Database

```bash
cd ~/public_html
wp db import ../backups/pre_square_db_YYYYMMDD_HHMMSS.sql
```

### Step 2: Restore Plugins (Optional)

If plugin files were changed:

```bash
cd ~
rm -rf ~/public_html/wp-content/plugins/
tar -xzf backups/pre_square_plugins_YYYYMMDD_HHMMSS.tar.gz -C ~/public_html/
```

### Step 3: Reactivate Original Plugins

```bash
cd ~/public_html
wp plugin activate MtcWooBleepIntegration
wp plugin activate woocommerce-gateway-stripe
wp plugin deactivate woocommerce-square
```

### Step 4: Clear Caches

```bash
cd ~/public_html
wp cache flush
wp rewrite flush
```

## Key Questions Answered

### Q: Do we simply repeat the setup process on the live site?

**Partially yes, but with a shortcut.** Since staging is on the same server:

1. **Plugin files**: Push via git (`git push origin`) or rsync directly
2. **Database/products**: Sync or export/import from staging
3. **Square connection**: May need to reconnect if using different Square accounts for staging vs production

You don't need to install plugins fresh - they can be copied/synced from staging.

### Q: Do we need a PR on staging before pushing to live?

**For this specific case, no formal PR is needed because:**
- This is a server-level git setup (not Bitbucket)
- `origin` is a direct local path, not a remote repository
- Changes are pushed directly from `public_client` to `public_html`

**However, recommended practice:**
1. Commit all changes on staging first
2. Review git diff before pushing
3. Create backup before push
4. Document what was pushed

### Q: Is there a better deployment approach?

**Current approach is suitable** for this architecture where staging and production share a server. For future improvements:

1. **Add Bitbucket/CI**: Track code in a remote repository for better history and team collaboration
2. **Automate backups**: Script the pre-deployment backup process
3. **Staging sync script**: Create a reverse of `sync.sh` for production updates

## Summary Checklist

- [ ] Backups created (database + plugins)
- [ ] Code pushed from staging to production
- [ ] Database synced (full or selective)
- [ ] Square connection verified/reconnected on production
- [ ] Old plugins deactivated (Bleep, Stripe)
- [ ] Old products cleaned up (if needed)
- [ ] Caches cleared
- [ ] Test purchase completed
- [ ] Stock sync verified
- [ ] Team notified of go-live

## Support

- **Square Support**: support.squareup.com
- **WooCommerce Square Docs**: https://woocommerce.com/document/woocommerce-square/
