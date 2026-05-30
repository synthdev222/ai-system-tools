# Backup Guide

## Automated Backups

Backups run daily at 03:00 UTC via cron:

```bash
# Crontab entry (root)
0 3 * * * /opt/synthmind/backup.sh >> /var/log/synthmind/backup.log 2>&1
```

## Backup Script
```bash
#!/bin/bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/var/backups/synthmind"

# Database backup
mysqldump -u root synthmind_wp > "$BACKUP_DIR/db_$TIMESTAMP.sql"

# File backup
tar -czf "$BACKUP_DIR/files_$TIMESTAMP.tar.gz" /var/www/ /opt/synthmind/

# Cleanup old backups (keep 7 days)
find "$BACKUP_DIR" -type f -mtime +7 -delete
```

## Recovery Procedures

### Database Recovery
```bash
mysql -u root synthmind_wp < /var/backups/synthmind/db_TIMESTAMP.sql
```

### Full System Recovery
```bash
# Restore files
tar -xzf /var/backups/synthmind/files_TIMESTAMP.tar.gz -C /

# Restart services
systemctl restart nginx php8.3-fpm mariadb synthmind-ai
```
