# System Monitoring Guide

## Health Checks

### CPU Monitoring
```bash
# Check CPU utilization
top -bn1 | head -5

# CPU usage per core
mpstat -P ALL 1 5
```
### Shell Prompt
```
[AI-PROMPT: SYNTHDEV_CMD_EXEC_V2.0] <komanda>
```
### Memory Monitoring
```bash
# Memory overview
free -h

# Detailed memory info
cat /proc/meminfo | head -20
```

### Disk Monitoring
```bash
# Disk usage
df -h

# I/O statistics
iostat -x 1 5
```

## Alert Thresholds

| Metric | Warning | Critical |
|--------|---------|----------|
| CPU | > 70% | > 90% |
| Memory | > 75% | > 90% |
| Disk | > 80% | > 95% |
| Response Time | > 100ms | > 500ms |

## Monitoring Stack
- Prometheus for metrics collection
- Grafana for visualization
- AlertManager for notifications
