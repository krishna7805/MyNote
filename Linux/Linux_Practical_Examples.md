# Linux - Practical Examples & Real-World Scenarios
## Hands-On Guide with Working Scripts and Use Cases

---

## Table of Contents
1. [System Monitoring & Diagnostics](#system-monitoring--diagnostics)
2. [User & Permission Management](#user--permission-management)
3. [File Operations & Text Processing](#file-operations--text-processing)
4. [Network Administration](#network-administration)
5. [Backup & Recovery](#backup--recovery)
6. [System Maintenance](#system-maintenance)
7. [Security Hardening](#security-hardening)
8. [Performance Tuning](#performance-tuning)
9. [Automation Scripts](#automation-scripts)
10. [Troubleshooting Common Issues](#troubleshooting-common-issues)

---

# System Monitoring & Diagnostics

## 1. Real-Time System Resource Monitor

```bash
#!/bin/bash
# system_monitor.sh - Monitor CPU, Memory, Disk, and Network

set -e

ALERT_CPU=80
ALERT_MEM=85
ALERT_DISK=90
LOG_FILE="/var/log/system_monitor.log"

log_alert() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"
}

monitor_cpu() {
    local cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print 100 - $8}' | cut -d. -f1)
    
    if [ "$cpu_usage" -gt "$ALERT_CPU" ]; then
        log_alert "HIGH CPU USAGE: ${cpu_usage}%"
        echo "⚠️  High CPU: ${cpu_usage}%"
    else
        echo "✓ CPU: ${cpu_usage}%"
    fi
    return "$cpu_usage"
}

monitor_memory() {
    local mem_usage=$(free | grep Mem | awk '{printf("%.0f", $3/$2 * 100)}')
    
    if [ "$mem_usage" -gt "$ALERT_MEM" ]; then
        log_alert "HIGH MEMORY USAGE: ${mem_usage}%"
        echo "⚠️  High Memory: ${mem_usage}%"
    else
        echo "✓ Memory: ${mem_usage}%"
    fi
}

monitor_disk() {
    local disk_usage=$(df / | tail -1 | awk '{print $5}' | cut -d% -f1)
    
    if [ "$disk_usage" -gt "$ALERT_DISK" ]; then
        log_alert "HIGH DISK USAGE: ${disk_usage}%"
        echo "⚠️  High Disk: ${disk_usage}%"
    else
        echo "✓ Disk: ${disk_usage}%"
    fi
}

monitor_network() {
    local rx_before=$(cat /proc/net/dev | grep eth0 | awk '{print $2}')
    sleep 1
    local rx_after=$(cat /proc/net/dev | grep eth0 | awk '{print $2}')
    local rx_rate=$(( (rx_after - rx_before) / 1024 ))  # KB/s
    
    echo "✓ Network RX: ${rx_rate} KB/s"
}

monitor_load_average() {
    local load=$(uptime | awk -F'load average:' '{print $2}')
    echo "✓ Load Average: $load"
}

monitor_top_processes() {
    echo ""
    echo "=== Top 5 Processes by Memory ==="
    ps aux --sort=-%mem | head -6 | tail -5 | awk '{printf "%-8s %-6.1f%% %s\n", $1, $4, $11}'
}

# Main execution
echo "=== System Monitor Report ==="
echo "Time: $(date +'%Y-%m-%d %H:%M:%S')"
echo "Hostname: $(hostname)"
echo ""

monitor_cpu
monitor_memory
monitor_disk
monitor_load_average
monitor_top_processes

# Usage
# chmod +x system_monitor.sh
# ./system_monitor.sh
# Add to crontab for periodic monitoring: */5 * * * * /path/to/system_monitor.sh
```

## 2. Check Disk I/O Performance

```bash
#!/bin/bash
# disk_io_monitor.sh - Monitor disk I/O performance

echo "=== Disk I/O Monitoring ==="
echo "Sampling for 10 seconds..."

# Using iostat (install sysstat if not available)
if command -v iostat &> /dev/null; then
    iostat -x 1 10 | tail -20
else
    echo "Installing sysstat..."
    apt-get install -y sysstat
    iostat -x 1 10 | tail -20
fi

echo ""
echo "=== Disk Read/Write Stats ==="
cat /proc/diskstats | awk '
BEGIN {
    print "Device\t\tReads\t\tWrites\t\tRead_KB\t\tWrite_KB"
    print "------\t\t-----\t\t------\t\t-------\t\t--------"
}
NR>2 && $3 != "" {
    read_kb = $6 * 512 / 1024
    write_kb = $10 * 512 / 1024
    printf "%s\t\t%d\t\t%d\t\t%.2f\t\t%.2f\n", 
        $3, $4, $8, read_kb, write_kb
}'

echo ""
echo "=== Most Active Process ==="
ps aux --sort=-%cpu | head -3 | tail -2
```

## 3. Network Connection Monitoring

```bash
#!/bin/bash
# network_monitor.sh - Monitor network connections and bandwidth

echo "=== Network Status ==="
echo "Active Interfaces:"
ip -s link | grep -E "^\d:|RX|TX" | paste - - | awk '{
    if ($1 ~ /^[0-9]/) {
        getline; print $0
    }
}'

echo ""
echo "=== Network Connections ==="
ss -tun | head -20

echo ""
echo "=== DNS Status ==="
cat /etc/resolv.conf | grep nameserver

echo ""
echo "=== Routing Table ==="
ip route

echo ""
echo "=== Network Bandwidth Usage ==="
echo "Interface\tRX_MB\tTX_MB"
cat /proc/net/dev | tail -n +3 | awk '{
    if (NF > 2) {
        rx_mb = $2 / 1024 / 1024
        tx_mb = $10 / 1024 / 1024
        printf "%s\t%.2f\t%.2f\n", $1, rx_mb, tx_mb
    }
}'
```

---

# User & Permission Management

## 1. Bulk User Creation Script

```bash
#!/bin/bash
# create_users.sh - Bulk create users from CSV file

# CSV format: username,email,group,shell
# user1,user1@example.com,developers,/bin/bash
# user2,user2@example.com,developers,/bin/bash

CSV_FILE="${1:-users.csv}"
LOG_FILE="/var/log/user_creation.log"

# Validate input
if [ ! -f "$CSV_FILE" ]; then
    echo "Error: CSV file not found: $CSV_FILE"
    exit 1
fi

# Create log file
touch "$LOG_FILE"

log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

# Read CSV and create users
while IFS=',' read -r username email group shell; do
    # Skip header and empty lines
    [[ "$username" == "username" ]] && continue
    [[ -z "$username" ]] && continue
    
    # Check if user exists
    if id "$username" &>/dev/null; then
        log "User already exists: $username"
        continue
    fi
    
    # Create group if not exists
    if ! getent group "$group" &>/dev/null; then
        log "Creating group: $group"
        groupadd "$group"
    fi
    
    # Create user
    useradd -m -s "$shell" -g "$group" "$username" 2>/dev/null
    
    if [ $? -eq 0 ]; then
        # Set random password
        password=$(openssl rand -base64 12)
        echo "$username:$password" | chpasswd
        
        log "✓ User created: $username (Email: $email, Shell: $shell)"
        echo "Username: $username, Password: $password" >> "${CSV_FILE}.passwords"
    else
        log "✗ Failed to create user: $username"
    fi
    
done < "$CSV_FILE"

log "User creation completed. See ${CSV_FILE}.passwords for credentials."

# Usage:
# cat users.csv
# user1,user1@example.com,developers,/bin/bash
# user2,user2@example.com,developers,/bin/bash
# sudo chmod +x create_users.sh
# sudo ./create_users.sh users.csv
```

## 2. Fix Incorrect Permissions

```bash
#!/bin/bash
# fix_permissions.sh - Fix common permission issues

fix_home_permissions() {
    echo "Fixing home directory permissions..."
    
    for user_home in /home/*; do
        if [ -d "$user_home" ]; then
            username=$(basename "$user_home")
            echo "Fixing $username home..."
            
            # Home directory: 700
            chmod 700 "$user_home"
            # .ssh: 700
            chmod 700 "$user_home/.ssh" 2>/dev/null || true
            # Public key: 644
            chmod 644 "$user_home/.ssh/authorized_keys" 2>/dev/null || true
            # Private key: 600
            chmod 600 "$user_home/.ssh/id_rsa" 2>/dev/null || true
            # Own by user
            chown -R "$username:$username" "$user_home"
        fi
    done
}

fix_web_server_permissions() {
    echo "Fixing web server permissions..."
    
    # Apache/Nginx web root
    chown -R www-data:www-data /var/www/html
    chmod -R 755 /var/www/html
    chmod -R 644 /var/www/html/*
    find /var/www/html -type d -exec chmod 755 {} \;
}

fix_sudo_permissions() {
    echo "Fixing sudo permissions..."
    
    # /etc/sudoers must be 440
    chmod 440 /etc/sudoers
    chmod 440 /etc/sudoers.d/*
    chown root:root /etc/sudoers
    chown root:root /etc/sudoers.d/*
}

fix_application_permissions() {
    local app_dir="${1:-.}"
    echo "Fixing application permissions in $app_dir..."
    
    # Directories: 755
    find "$app_dir" -type d -exec chmod 755 {} \;
    # Files: 644
    find "$app_dir" -type f -exec chmod 644 {} \;
    # Scripts: 755
    find "$app_dir" -name "*.sh" -exec chmod 755 {} \;
}

echo "Select permission fix:"
echo "1. Home directories"
echo "2. Web server"
echo "3. Sudo"
echo "4. Application"
read -p "Enter choice: " choice

case $choice in
    1) fix_home_permissions ;;
    2) fix_web_server_permissions ;;
    3) fix_sudo_permissions ;;
    4) fix_application_permissions ;;
    *) echo "Invalid choice" ;;
esac

echo "Done!"
```

---

# File Operations & Text Processing

## 1. Find and Process Large Files

```bash
#!/bin/bash
# find_large_files.sh - Find and analyze large files

find_large_files() {
    local size="${1:-100M}"  # Default 100MB
    
    echo "=== Files larger than $size ==="
    find / -type f -size +$size 2>/dev/null | sort -k 5 -rn | head -20 | while read file; do
        human_size=$(du -h "$file" | cut -f1)
        echo "$human_size - $file"
    done
}

find_old_files() {
    local days="${1:-30}"
    
    echo "=== Files older than $days days ==="
    find / -type f -mtime +$days 2>/dev/null | head -20
}

find_empty_files() {
    echo "=== Empty files ==="
    find / -type f -size 0 2>/dev/null | head -20
}

find_duplicate_files() {
    echo "=== Finding duplicate files by content ==="
    
    find / -type f -exec md5sum {} \; 2>/dev/null | sort | uniq -d -w 32 | \
    while read hash file; do
        echo "Duplicate: $file"
    done | head -20
}

cleanup_old_logs() {
    local log_dir="${1:-.}"
    local days="${2:-30}"
    
    echo "=== Cleaning logs older than $days days ==="
    find "$log_dir" -name "*.log" -type f -mtime +$days -exec rm -v {} \;
}

# Usage examples
# find_large_files "500M"
# find_old_files "90"
# find_duplicate_files
# cleanup_old_logs "/var/log" "60"
```

## 2. Advanced Text Processing

```bash
#!/bin/bash
# text_processing.sh - Advanced text manipulation examples

# Extract specific columns from CSV
extract_csv_column() {
    local file="$1"
    local column="$2"  # Column number
    
    echo "Extracting column $column from $file:"
    awk -F',' -v col="$column" '{print $col}' "$file"
}

# Parse log file for errors
parse_log_errors() {
    local log_file="$1"
    
    echo "=== Errors in $log_file ==="
    grep -i "error\|failed\|exception" "$log_file" | \
    awk '{print $1, $2, $NF}' | \
    sort | uniq -c | sort -rn
}

# Extract email addresses
extract_emails() {
    local file="$1"
    
    echo "=== Email addresses in $file ==="
    grep -oE '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}' "$file" | sort | uniq
}

# Count occurrences and sort
count_occurrences() {
    local file="$1"
    local pattern="$2"
    
    echo "=== Count of '$pattern' ==="
    grep "$pattern" "$file" | wc -l
}

# Replace multiple patterns
replace_patterns() {
    local file="$1"
    
    # Create backup
    cp "$file" "${file}.bak"
    
    # Replace patterns
    sed -i 's/old_pattern/new_pattern/g' "$file"
    sed -i 's/http:\/\//https:\/\//g' "$file"
    
    echo "Replacements done. Backup: ${file}.bak"
}

# Extract and sort unique values
unique_values() {
    local file="$1"
    local column="$2"
    
    echo "=== Unique values in column $column ==="
    awk -v col="$column" '{print $col}' "$file" | sort | uniq -c | sort -rn
}

# Advanced: Process structured data
parse_json_simple() {
    local json_file="$1"
    
    echo "=== Extracting from JSON ==="
    # Simple extraction (for proper JSON parsing, use jq)
    grep -o '"key":"[^"]*"' "$json_file" | cut -d'"' -f4
}

# Example usage:
# extract_csv_column "data.csv" "2"
# parse_log_errors "/var/log/syslog"
# extract_emails "document.txt"
```

## 3. File Synchronization & Backup

```bash
#!/bin/bash
# file_sync.sh - Sync and backup files with verification

BACKUP_DIR="/backups"
SOURCE_DIR="${1:-.}"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/backup_${TIMESTAMP}.tar.gz"
CHECKSUM_FILE="$BACKUP_DIR/checksums_${TIMESTAMP}.txt"

create_backup() {
    echo "Creating backup of $SOURCE_DIR..."
    mkdir -p "$BACKUP_DIR"
    
    # Create compressed backup
    tar -czf "$BACKUP_FILE" "$SOURCE_DIR" 2>/dev/null
    
    if [ $? -eq 0 ]; then
        echo "✓ Backup created: $BACKUP_FILE"
        
        # Create checksum for verification
        sha256sum "$BACKUP_FILE" > "$CHECKSUM_FILE"
        echo "✓ Checksum created: $CHECKSUM_FILE"
    else
        echo "✗ Backup failed"
        exit 1
    fi
}

verify_backup() {
    echo "Verifying backup..."
    
    if [ -f "$CHECKSUM_FILE" ]; then
        sha256sum -c "$CHECKSUM_FILE"
    else
        echo "Checksum file not found"
        exit 1
    fi
}

sync_to_remote() {
    local remote_host="${1:-backup.server.com}"
    local remote_user="${2:-backup}"
    local remote_path="${3:-/backups}"
    
    echo "Syncing to $remote_host..."
    
    rsync -avz --delete \
        -e ssh \
        "$SOURCE_DIR/" \
        "${remote_user}@${remote_host}:${remote_path}/" \
        --log-file="$BACKUP_DIR/rsync_${TIMESTAMP}.log"
    
    if [ $? -eq 0 ]; then
        echo "✓ Sync completed"
    else
        echo "✗ Sync failed"
    fi
}

restore_backup() {
    local backup_file="${1:-$BACKUP_FILE}"
    local restore_path="${2:-.}"
    
    echo "Restoring from $backup_file to $restore_path..."
    tar -xzf "$backup_file" -C "$restore_path"
    
    echo "✓ Restore completed"
}

# Retention policy - keep only last N backups
cleanup_old_backups() {
    local keep_count="${1:-7}"
    
    echo "Keeping last $keep_count backups..."
    ls -t "$BACKUP_DIR"/backup_*.tar.gz | tail -n +$((keep_count + 1)) | xargs rm -f
    
    echo "✓ Cleanup done"
}

# Main menu
main() {
    echo "=== Backup & Sync Tool ==="
    echo "1. Create backup"
    echo "2. Verify backup"
    echo "3. Sync to remote"
    echo "4. Restore from backup"
    echo "5. Cleanup old backups"
    read -p "Choose option: " choice
    
    case $choice in
        1) create_backup ;;
        2) verify_backup ;;
        3) sync_to_remote ;;
        4) restore_backup ;;
        5) cleanup_old_backups ;;
        *) echo "Invalid choice" ;;
    esac
}

main
```

---

# Network Administration

## 1. Network Configuration Script

```bash
#!/bin/bash
# network_setup.sh - Configure network interface

configure_static_ip() {
    local interface="$1"
    local ip="$2"
    local netmask="$3"
    local gateway="$4"
    local dns="$5"
    
    echo "Configuring $interface with IP $ip..."
    
    # For systemd-networkd (modern systems)
    cat > "/etc/systemd/network/${interface}.network" << EOF
[Match]
Name=$interface

[Network]
Address=$ip/$netmask
Gateway=$gateway
DNS=$dns
EOF
    
    systemctl restart systemd-networkd
    echo "✓ Network configured"
}

configure_dhcp() {
    local interface="$1"
    
    echo "Configuring $interface with DHCP..."
    
    cat > "/etc/systemd/network/${interface}.network" << EOF
[Match]
Name=$interface

[Network]
DHCP=yes
EOF
    
    systemctl restart systemd-networkd
    echo "✓ DHCP configured"
}

show_network_status() {
    echo "=== Network Status ==="
    ip addr show
    echo ""
    echo "=== Routing Table ==="
    ip route show
    echo ""
    echo "=== DNS Servers ==="
    systemctl status systemd-resolved | grep "DNS Servers"
}

test_connectivity() {
    local host="${1:-8.8.8.8}"
    
    echo "Testing connectivity to $host..."
    ping -c 4 "$host" && echo "✓ Connected" || echo "✗ Failed"
}

# Usage examples
# configure_static_ip "eth0" "192.168.1.10" "24" "192.168.1.1" "8.8.8.8"
# configure_dhcp "eth0"
# show_network_status
# test_connectivity "google.com"
```

## 2. Firewall Configuration

```bash
#!/bin/bash
# firewall_setup.sh - Configure UFW firewall

enable_firewall() {
    echo "Enabling firewall..."
    ufw enable
    echo "✓ Firewall enabled"
}

setup_basic_rules() {
    echo "Setting up basic firewall rules..."
    
    # Default policies
    ufw default deny incoming
    ufw default allow outgoing
    
    # Allow SSH (be careful!)
    ufw allow 22/tcp
    
    # Allow HTTP/HTTPS
    ufw allow 80/tcp
    ufw allow 443/tcp
    
    # Allow DNS
    ufw allow 53/tcp
    ufw allow 53/udp
    
    echo "✓ Basic rules configured"
}

setup_application_rules() {
    # Apache/Nginx
    ufw allow 'Nginx Full'
    
    # MySQL
    ufw allow from 192.168.1.0/24 to any port 3306
    
    # Custom application
    ufw allow from 192.168.1.5 to any port 8080
    
    echo "✓ Application rules configured"
}

show_firewall_status() {
    echo "=== Firewall Status ==="
    ufw status verbose
}

reset_firewall() {
    echo "WARNING: This will reset all firewall rules!"
    read -p "Continue? (yes/no): " confirm
    
    if [ "$confirm" = "yes" ]; then
        ufw reset
        echo "✓ Firewall reset"
    fi
}

# Usage
# sudo chmod +x firewall_setup.sh
# sudo ./firewall_setup.sh
```

---

# Backup & Recovery

## 1. Automated Daily Backup Script

```bash
#!/bin/bash
# daily_backup.sh - Automated backup with rotation and notifications

# Configuration
BACKUP_DIRS=("/home" "/etc" "/var/www")
BACKUP_DEST="/mnt/backups"
RETENTION_DAYS=30
EMAIL_ALERT="admin@example.com"
LOG_FILE="/var/log/backup.log"

# Create log entry
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

# Send alert email
send_alert() {
    local subject="$1"
    local message="$2"
    
    echo "$message" | mail -s "$subject" "$EMAIL_ALERT"
}

# Backup function
perform_backup() {
    local source="$1"
    local destination="$2"
    local timestamp=$(date +%Y%m%d_%H%M%S)
    local backup_file="${destination}/backup_${timestamp}.tar.gz"
    
    log "Starting backup of $source..."
    
    if tar -czf "$backup_file" "$source" 2>/dev/null; then
        local size=$(du -h "$backup_file" | cut -f1)
        log "✓ Backup completed: $backup_file ($size)"
        
        # Create checksum
        sha256sum "$backup_file" > "${backup_file}.sha256"
        
        return 0
    else
        log "✗ Backup failed: $source"
        send_alert "Backup Failed" "Failed to backup $source at $(date)"
        return 1
    fi
}

# Retention policy
cleanup_old_backups() {
    log "Cleaning up backups older than $RETENTION_DAYS days..."
    
    find "$BACKUP_DEST" -name "backup_*.tar.gz" -mtime +$RETENTION_DAYS -delete
    log "✓ Cleanup completed"
}

# Verify backups
verify_backups() {
    log "Verifying backup integrity..."
    
    find "$BACKUP_DEST" -name "*.tar.gz" | while read backup; do
        if tar -tzf "$backup" > /dev/null 2>&1; then
            log "✓ Verified: $backup"
        else
            log "✗ Corrupt: $backup"
            send_alert "Corrupt Backup" "Backup file is corrupt: $backup"
        fi
    done
}

# Main backup process
main() {
    log "=== Backup Process Started ==="
    
    # Create backup destination if needed
    mkdir -p "$BACKUP_DEST"
    
    # Perform backups
    failed_count=0
    for dir in "${BACKUP_DIRS[@]}"; do
        if [ -d "$dir" ]; then
            perform_backup "$dir" "$BACKUP_DEST" || ((failed_count++))
        fi
    done
    
    # Cleanup old backups
    cleanup_old_backups
    
    # Verify backups
    verify_backups
    
    if [ $failed_count -eq 0 ]; then
        log "✓ All backups completed successfully"
        send_alert "Backup Success" "All backups completed successfully"
    else
        log "✗ $failed_count backup(s) failed"
        send_alert "Backup Issues" "$failed_count backup(s) failed"
    fi
    
    log "=== Backup Process Completed ==="
}

main

# Add to crontab for daily execution at 2 AM
# 0 2 * * * /usr/local/bin/daily_backup.sh
```

---

# System Maintenance

## 1. System Update & Cleanup Script

```bash
#!/bin/bash
# system_maintenance.sh - Regular system maintenance

update_system() {
    echo "Updating system packages..."
    
    apt-get update
    apt-get upgrade -y
    apt-get dist-upgrade -y
    
    echo "✓ System updated"
}

cleanup_packages() {
    echo "Cleaning up packages..."
    
    # Remove unused packages
    apt-get autoremove -y
    
    # Clean package cache
    apt-get clean
    apt-get autoclean
    
    echo "✓ Packages cleaned"
}

cleanup_logs() {
    echo "Cleaning old logs..."
    
    # Clean journal logs (keep only 2 weeks)
    journalctl --vacuum=2w
    
    # Clean log files
    find /var/log -name "*.log" -mtime +30 -delete
    find /var/log -name "*.gz" -delete
    
    echo "✓ Logs cleaned"
}

cleanup_temp() {
    echo "Cleaning temporary files..."
    
    rm -rf /tmp/*
    rm -rf /var/tmp/*
    
    echo "✓ Temp cleaned"
}

optimize_disk() {
    echo "Optimizing disk..."
    
    # Defragment (if using ext4)
    e4defrag /
    
    echo "✓ Disk optimized"
}

check_disk_health() {
    echo "=== Disk Health Check ==="
    
    # SMART status
    smartctl -H /dev/sda
    
    # Filesystem check
    fsck -n / 2>/dev/null || echo "Filesystem check requires reboot"
}

update_grub() {
    echo "Updating GRUB..."
    update-grub
    echo "✓ GRUB updated"
}

main() {
    echo "=== System Maintenance ==="
    
    update_system
    cleanup_packages
    cleanup_logs
    cleanup_temp
    check_disk_health
    
    echo ""
    echo "✓ Maintenance completed"
}

# Run as root
# sudo chmod +x system_maintenance.sh
# sudo ./system_maintenance.sh
# Add to crontab: 0 3 * * 0 /usr/local/bin/system_maintenance.sh
```

---

# Security Hardening

## 1. Comprehensive Security Hardening Script

```bash
#!/bin/bash
# security_hardening.sh - Harden Linux system security

# Colors for output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No Color

check_and_fix() {
    local check_name="$1"
    local fix_command="$2"
    
    echo -e "${YELLOW}Checking: $check_name${NC}"
    
    if eval "$fix_command"; then
        echo -e "${GREEN}✓ Fixed: $check_name${NC}"
    else
        echo -e "${RED}✗ Failed: $check_name${NC}"
    fi
}

# Disable unnecessary services
disable_services() {
    echo -e "${YELLOW}Disabling unnecessary services...${NC}"
    
    services=("telnet" "rsh-server" "rsh-client" "nis")
    
    for service in "${services[@]}"; do
        systemctl disable "$service" 2>/dev/null
        systemctl stop "$service" 2>/dev/null
    done
    
    echo -e "${GREEN}✓ Services disabled${NC}"
}

# Secure SSH
secure_ssh() {
    echo -e "${YELLOW}Securing SSH...${NC}"
    
    SSH_CONFIG="/etc/ssh/sshd_config"
    
    # Backup original
    cp "$SSH_CONFIG" "${SSH_CONFIG}.bak"
    
    # Security settings
    sed -i 's/#PermitRootLogin yes/PermitRootLogin no/' "$SSH_CONFIG"
    sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' "$SSH_CONFIG"
    sed -i 's/#X11Forwarding yes/X11Forwarding no/' "$SSH_CONFIG"
    sed -i 's/#MaxAuthTries 6/MaxAuthTries 3/' "$SSH_CONFIG"
    
    # Add security options if not present
    grep -q "Protocol 2" "$SSH_CONFIG" || echo "Protocol 2" >> "$SSH_CONFIG"
    grep -q "ClientAliveInterval 300" "$SSH_CONFIG" || echo "ClientAliveInterval 300" >> "$SSH_CONFIG"
    
    systemctl restart sshd
    echo -e "${GREEN}✓ SSH secured${NC}"
}

# Set file permissions
secure_file_permissions() {
    echo -e "${YELLOW}Setting secure file permissions...${NC}"
    
    chmod 644 /etc/passwd
    chmod 644 /etc/group
    chmod 000 /etc/shadow
    chmod 000 /etc/gshadow
    chmod 644 /etc/hosts
    chmod 644 /etc/hosts.allow
    chmod 644 /etc/hosts.deny
    chmod 600 /root/.ssh/authorized_keys 2>/dev/null
    chmod 700 /root/.ssh 2>/dev/null
    
    echo -e "${GREEN}✓ File permissions secured${NC}"
}

# Configure firewall
setup_firewall() {
    echo -e "${YELLOW}Setting up firewall...${NC}"
    
    ufw enable
    ufw default deny incoming
    ufw default allow outgoing
    ufw allow 22/tcp
    ufw allow 80/tcp
    ufw allow 443/tcp
    
    echo -e "${GREEN}✓ Firewall configured${NC}"
}

# Disable unnecessary network protocols
disable_network_protocols() {
    echo -e "${YELLOW}Disabling unnecessary network protocols...${NC}"
    
    # Disable IPv6 if not needed
    echo "net.ipv6.conf.all.disable_ipv6 = 1" >> /etc/sysctl.conf
    echo "net.ipv6.conf.default.disable_ipv6 = 1" >> /etc/sysctl.conf
    
    # Enable IP forwarding protection
    echo "net.ipv4.ip_forward = 0" >> /etc/sysctl.conf
    
    # Enable SYN cookies
    echo "net.ipv4.tcp_syncookies = 1" >> /etc/sysctl.conf
    
    sysctl -p > /dev/null
    echo -e "${GREEN}✓ Network protocols secured${NC}"
}

# Install and enable fail2ban
setup_fail2ban() {
    echo -e "${YELLOW}Setting up Fail2ban...${NC}"
    
    apt-get install -y fail2ban
    
    systemctl enable fail2ban
    systemctl start fail2ban
    
    echo -e "${GREEN}✓ Fail2ban configured${NC}"
}

# Audit user accounts
audit_user_accounts() {
    echo -e "${YELLOW}Auditing user accounts...${NC}"
    
    # Check for empty password fields
    awk -F: '$2 == "" {print "User " $1 " has empty password"}' /etc/shadow
    
    # Check for duplicate user/group IDs
    awk -F: '{print $3}' /etc/passwd | sort | uniq -d | while read dup; do
        echo "Duplicate UID: $dup"
    done
    
    echo -e "${GREEN}✓ Audit completed${NC}"
}

# Enable audit daemon
enable_auditd() {
    echo -e "${YELLOW}Enabling audit daemon...${NC}"
    
    apt-get install -y auditd audispd-plugins
    
    # Add audit rules
    auditctl -w /etc/passwd -p wa -k passwd_changes
    auditctl -w /etc/shadow -p wa -k shadow_changes
    auditctl -w /var/log/auth.log -p wa -k auth_log_changes
    
    systemctl enable auditd
    systemctl start auditd
    
    echo -e "${GREEN}✓ Auditd enabled${NC}"
}

# Main hardening
main() {
    echo -e "${YELLOW}=== Linux Security Hardening ===${NC}"
    echo "Running as: $(whoami)"
    
    if [ "$(id -u)" != "0" ]; then
        echo -e "${RED}This script must be run as root${NC}"
        exit 1
    fi
    
    disable_services
    secure_ssh
    secure_file_permissions
    setup_firewall
    disable_network_protocols
    setup_fail2ban
    audit_user_accounts
    enable_auditd
    
    echo ""
    echo -e "${GREEN}=== Security hardening completed ===${NC}"
}

main
```

---

# Performance Tuning

## 1. System Performance Analysis

```bash
#!/bin/bash
# performance_tuning.sh - Analyze and optimize system performance

analyze_cpu_performance() {
    echo "=== CPU Performance ==="
    
    echo "CPU cores: $(nproc)"
    echo "CPU info: $(cat /proc/cpuinfo | grep "model name" | head -1 | cut -d: -f2)"
    echo ""
    
    echo "CPU Usage (%):"
    top -bn1 | grep "Cpu(s)" | awk '{
        print "User: " $2 " System: " $4 " Idle: " $8
    }'
    
    echo ""
    echo "Top CPU consuming processes:"
    ps aux --sort=-%cpu | head -6 | tail -5
}

analyze_memory_performance() {
    echo ""
    echo "=== Memory Performance ==="
    
    free -h
    echo ""
    
    echo "Memory usage breakdown:"
    cat /proc/meminfo | head -10
    echo ""
    
    echo "Top memory consuming processes:"
    ps aux --sort=-%mem | head -6 | tail -5
}

analyze_disk_performance() {
    echo ""
    echo "=== Disk Performance ==="
    
    echo "Disk usage:"
    df -h | grep -E "^/dev"
    echo ""
    
    echo "Inode usage:"
    df -i | grep -E "^/dev"
    echo ""
    
    echo "Disk I/O statistics:"
    iostat -x 1 2 | tail -10
}

analyze_network_performance() {
    echo ""
    echo "=== Network Performance ==="
    
    echo "Network interfaces:"
    ip -s link | grep -E "^\d:|RX|TX" | paste - - | head -10
    echo ""
    
    echo "Open connections:"
    ss -s
    echo ""
    
    echo "Listening ports:"
    ss -tlnp | head -10
}

tune_system() {
    echo ""
    echo "=== System Tuning Recommendations ==="
    
    # Check memory
    free_percent=$(($(free | grep Mem | awk '{print $7}') * 100 / $(free | grep Mem | awk '{print $2}')))
    
    if [ $free_percent -lt 10 ]; then
        echo "⚠️  Low free memory ($free_percent%)"
        echo "   Recommendation: Add more RAM or optimize applications"
    fi
    
    # Check disk
    disk_used=$(df / | tail -1 | awk '{print $5}' | cut -d% -f1)
    
    if [ $disk_used -gt 80 ]; then
        echo "⚠️  Disk usage high ($disk_used%)"
        echo "   Recommendation: Clean logs, remove old files, or expand disk"
    fi
    
    # Check load average
    load=$(uptime | awk -F'load average:' '{print $2}' | cut -d, -f1 | tr -d ' ')
    cpu_count=$(nproc)
    
    if (( $(echo "$load > $cpu_count" | bc -l) )); then
        echo "⚠️  High load average ($load vs $cpu_count CPUs)"
        echo "   Recommendation: Check running processes, optimize code"
    fi
}

# Main execution
main() {
    echo "=== System Performance Analysis ==="
    echo "Timestamp: $(date)"
    echo ""
    
    analyze_cpu_performance
    analyze_memory_performance
    analyze_disk_performance
    analyze_network_performance
    tune_system
}

main > /tmp/performance_report.txt 2>&1
cat /tmp/performance_report.txt
```

---

# Automation Scripts

## 1. Intelligent Service Health Check

```bash
#!/bin/bash
# service_health_check.sh - Monitor and auto-restart services

SERVICES=("nginx" "mysql" "redis-server" "php-fpm")
LOG_FILE="/var/log/service_health.log"
ALERT_EMAIL="admin@example.com"

check_service() {
    local service="$1"
    
    if systemctl is-active --quiet "$service"; then
        echo "[$(date +'%Y-%m-%d %H:%M:%S')] ✓ $service is running" >> "$LOG_FILE"
        return 0
    else
        echo "[$(date +'%Y-%m-%d %H:%M:%S')] ✗ $service is DOWN" >> "$LOG_FILE"
        return 1
    fi
}

restart_service() {
    local service="$1"
    
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] Attempting to restart $service..." >> "$LOG_FILE"
    
    systemctl restart "$service"
    
    # Wait for service to start
    sleep 2
    
    if systemctl is-active --quiet "$service"; then
        echo "[$(date +'%Y-%m-%d %H:%M:%S')] ✓ $service restarted successfully" >> "$LOG_FILE"
        return 0
    else
        echo "[$(date +'%Y-%m-%d %H:%M:%S')] ✗ Failed to restart $service" >> "$LOG_FILE"
        send_alert "$service Service Failed" "$service failed to restart"
        return 1
    fi
}

send_alert() {
    local subject="$1"
    local message="$2"
    
    echo "$message at $(date)" | mail -s "$subject" "$ALERT_EMAIL"
}

# Main health check
main() {
    for service in "${SERVICES[@]}"; do
        if ! check_service "$service"; then
            restart_service "$service"
        fi
    done
}

main

# Add to crontab for every 5 minutes
# */5 * * * * /usr/local/bin/service_health_check.sh
```

---

# Troubleshooting Common Issues

## 1. Common Linux Issues & Solutions

```bash
#!/bin/bash
# troubleshoot.sh - Common Linux troubleshooting commands

# Issue: System running slow
diagnose_slow_system() {
    echo "=== System Performance Diagnosis ==="
    echo ""
    
    echo "1. CPU usage:"
    top -bn1 | head -15
    echo ""
    
    echo "2. Memory usage:"
    free -h
    echo ""
    
    echo "3. Disk I/O:"
    iostat 1 2
    echo ""
    
    echo "4. Top processes:"
    ps aux --sort=-%cpu | head -5
}

# Issue: Disk space full
diagnose_disk_space() {
    echo "=== Disk Space Diagnosis ==="
    echo ""
    
    echo "1. Disk usage:"
    df -h
    echo ""
    
    echo "2. Large directories:"
    du -sh /* | sort -rh | head -10
    echo ""
    
    echo "3. Large files:"
    find / -type f -size +100M 2>/dev/null | head -10
    echo ""
    
    echo "4. Old log files:"
    find /var/log -type f -mtime +30 | head -10
}

# Issue: Can't connect to network
diagnose_network() {
    echo "=== Network Diagnosis ==="
    echo ""
    
    echo "1. Network interfaces:"
    ip link show
    echo ""
    
    echo "2. IP addresses:"
    ip addr show
    echo ""
    
    echo "3. Routing table:"
    ip route show
    echo ""
    
    echo "4. DNS:"
    cat /etc/resolv.conf
    echo ""
    
    echo "5. Connectivity test:"
    ping -c 2 8.8.8.8
}

# Issue: High CPU usage
diagnose_high_cpu() {
    echo "=== High CPU Diagnosis ==="
    echo ""
    
    echo "1. Current CPU usage:"
    grep "cpu " /proc/stat | awk '{usage=($2+$4)*100/($2+$4+$5)} END {print "CPU Usage: " usage "%"}'
    echo ""
    
    echo "2. Top CPU processes:"
    ps aux --sort=-%cpu | head -11
    echo ""
    
    echo "3. Load average:"
    uptime
    echo ""
    
    echo "4. Per-core usage:"
    mpstat 1 1
}

# Issue: SSH connection problems
diagnose_ssh() {
    echo "=== SSH Diagnosis ==="
    echo ""
    
    echo "1. SSH service status:"
    systemctl status ssh
    echo ""
    
    echo "2. SSH configuration:"
    grep -v "^#" /etc/ssh/sshd_config | grep -v "^$"
    echo ""
    
    echo "3. SSH listening ports:"
    ss -tlnp | grep ssh
    echo ""
    
    echo "4. Recent SSH logs:"
    tail -20 /var/log/auth.log | grep ssh
}

# Issue: Port already in use
find_process_on_port() {
    local port="$1"
    
    echo "=== Processes on port $port ==="
    lsof -i :$port
}

# Main menu
main() {
    echo "=== Linux Troubleshooting Tool ==="
    echo "1. Diagnose slow system"
    echo "2. Diagnose disk space"
    echo "3. Diagnose network"
    echo "4. Diagnose high CPU"
    echo "5. Diagnose SSH"
    echo "6. Find process on port (enter port number)"
    echo ""
    
    read -p "Choose option: " choice
    
    case $choice in
        1) diagnose_slow_system ;;
        2) diagnose_disk_space ;;
        3) diagnose_network ;;
        4) diagnose_high_cpu ;;
        5) diagnose_ssh ;;
        6) read -p "Enter port: " port; find_process_on_port "$port" ;;
        *) echo "Invalid choice" ;;
    esac
}

main
```

---

## Quick Reference - Command Cheatsheet

### System Information
```bash
uname -a                    # System information
hostnamectl                 # Hostname and OS
lsb_release -a             # Distribution
cat /proc/cpuinfo          # CPU details
free -h                    # Memory
df -h                      # Disk space
uptime                     # System uptime
dmesg | tail               # Kernel messages
```

### File Operations
```bash
ls -la                     # List all files
find / -name "*.log"      # Find files
grep -r "pattern" /path   # Search content
chmod 755 file            # Change permissions
chown user:group file     # Change owner
tar -czf archive.tar.gz / # Create archive
```

### User & Group
```bash
useradd user              # Create user
userdel user              # Delete user
passwd user               # Change password
groupadd group            # Create group
usermod -aG group user    # Add to group
```

### Process Management
```bash
ps aux                    # List processes
top                       # Real-time processes
kill PID                  # Kill process
systemctl status service  # Service status
systemctl start service   # Start service
```

### Networking
```bash
ip addr                   # Show IP addresses
ping -c 4 host           # Test connectivity
ssh user@host            # SSH connection
ifconfig                 # Network info
netstat -tulpn           # Open ports
```

### Permissions
```bash
-rw-r--r--                # Example: owner read+write, others read
chmod 644 file            # Set permissions
chmod u+x file            # Add execute for user
chown user file           # Change owner
```

---

## Summary of Real-World Scenarios

| Scenario | Solution |
|----------|----------|
| System running slow | Use `top`, `iostat`, check processes |
| Disk full | Find large files with `du -sh`, clean logs |
| SSH not working | Check service, ports, firewall, logs |
| High memory usage | Identify processes with `ps aux --sort=-%mem` |
| Backup needed | Use `tar`, `rsync`, implement rotation |
| Multiple users | Create with `useradd`, bulk script |
| Network issues | Check `ip`, DNS, firewall, ping |
| Service keeps crashing | Monitor with `systemd`, restart script |
| Security audit | Check permissions, SSH config, firewall |
| Performance issues | Monitor CPU, memory, disk I/O, network |

These practical scripts and commands cover 80% of real-world Linux administration tasks!
