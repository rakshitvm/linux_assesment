

---

## 1. Configure SMTP on Localhost

Setting up Postfix to handle local mail delivery.

### Step 1: Install Postfix

During the installation wizard, choose **"Local only"**.
```bash
sudo apt update
sudo apt install postfix mailutils
```

### Step 2: Configure Postfix

Edit the main configuration file:
```bash
sudo vim /etc/postfix/main.cf
```

Ensure the following settings:
```
myhostname = localhost
mydestination = localhost, localhost.localdomain
inet_interfaces = loopback-only
```

### Step 3: Restart Postfix
```bash
sudo systemctl restart postfix
```

### Step 4: Test Mail Delivery
```bash
echo "Hello SMTP test" | mail -s "Test Mail" your_username
```

Check your mail:
```bash
mail
```

---

## 2. Create a Non-Sudo User

Create a user that cannot execute sudo commands.

### Step 1: Create the User
```bash
sudo useradd -m testuser
```

### Step 2: Set Password
```bash
sudo passwd testuser
```

**Note:** A user cannot execute sudo commands as long as they are not added to the sudo group or listed in the sudoers file.

---

## 3. Create a Custom 'describe' Command

Configure the system so users can execute a `describe` command from anywhere to list files and folders in their current directory.

### Step 1: Edit Global Bash Configuration
```bash
sudo vim /etc/bash.bashrc
```

### Step 2: Add the Alias

Add the following line at the end of the file:
```bash
alias describe='ls -la'
```

### Step 3: Apply Changes
```bash
source /etc/bash.bashrc
```

Now users can type `describe` to list all files and folders with detailed information.

---

## 4. Find and Decompress Research Files

Automatically find and decompress a file named "research" with various compression extensions.

### Script: `decompress_research.sh`
```bash
#!/bin/bash

FILE_PATH=$(sudo find / -name "research.*" -print -quit 2>/dev/null)

if [ -z "$FILE_PATH" ]; then
    echo "File 'research' not found."
    exit 1
fi

echo "Found file at: $FILE_PATH"

case "$FILE_PATH" in
    *.gz)
        sudo gunzip "$FILE_PATH"
        echo "Decompressed with gunzip"
        ;;
    *.bz2)
        sudo bunzip2 "$FILE_PATH"
        echo "Decompressed with bunzip2"
        ;;
    *.zip)
        sudo unzip "$FILE_PATH" -d "$(dirname "$FILE_PATH")"
        echo "Decompressed with unzip"
        ;;
    *.tar.gz|*.tgz)
        sudo tar -xzvf "$FILE_PATH" -C "$(dirname "$FILE_PATH")"
        echo "Decompressed with tar"
        ;;
    *.xz)
        sudo unxz "$FILE_PATH"
        echo "Decompressed with unxz"
        ;;
    *.tar)
        sudo tar -xvf "$FILE_PATH" -C "$(dirname "$FILE_PATH")"
        echo "Extracted tar archive"
        ;;
    *)
        echo "Unknown compression type."
        exit 1
        ;;
esac

echo "Decompression complete."
```

### Make it Executable
```bash
chmod +x decompress_research.sh
```

---

## 5. Set Default File Permissions (No Permissions for New Files)

Configure the system so newly created files have no read, write, or execute permissions by default.

### Step 1: Edit Global Profile
```bash
sudo vim /etc/profile
```

### Step 2: Add umask Command

Add the following line:
```bash
umask 666
```

**Note:** This sets default permissions to `000` (no permissions) for new files. Users will need to explicitly grant permissions using `chmod`.

### Step 3: Apply Changes
```bash
source /etc/profile
```

---

## 6. Create a 'showtime' Systemd Service

Create a service that logs the current time every minute to a file in the user's home directory.

### Step 1: Create the Script
```bash
sudo vim /usr/local/bin/showtime.sh
```

Add the following content:
```bash
#!/bin/bash

OUTPUT_FILE="$HOME/current_time.txt"

while true; do
    date >> "$OUTPUT_FILE"
    sleep 60
done
```

### Step 2: Make it Executable
```bash
sudo chmod +x /usr/local/bin/showtime.sh
```

### Step 3: Create the Systemd Service File
```bash
sudo vim /etc/systemd/system/showtime.service
```

Add the following content:
```ini
[Unit]
Description=Show Time Service
After=network.target

[Service]
Type=simple
User=lenovo
ExecStart=/usr/local/bin/showtime.sh
Restart=always

[Install]
WantedBy=multi-user.target
```

**Note:** Replace `lenovo` with your actual username.

### Step 4: Reload Systemd and Start the Service
```bash
sudo systemctl daemon-reload
sudo systemctl start showtime.service
sudo systemctl enable showtime.service
```

### Step 5: Check Service Status
```bash
sudo systemctl status showtime.service
```

### Step 6: Verify Output
```bash
cat ~/current_time.txt
```

---



