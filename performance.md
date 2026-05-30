# Performance Tuning

## Nginx Optimization

```nginx
# Worker processes
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    multi_accept on;
    use epoll;
}

# Gzip compression
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_types text/plain application/json application/javascript text/css;
```

## PHP-FPM Tuning

```ini
; Pool configuration
pm = dynamic
pm.max_children = 20
pm.start_servers = 5
pm.min_spare_servers = 3
pm.max_spare_servers = 10
pm.max_requests = 1000
```

## MariaDB Optimization

```ini
[mysqld]
innodb_buffer_pool_size = 512M
innodb_log_file_size = 128M
query_cache_type = 1
query_cache_size = 64M
max_connections = 100
```

## Gunicorn Configuration

```bash
# Run with optimal workers
gunicorn -w 4 -b 127.0.0.1:5000 --timeout 30 app:app
```
