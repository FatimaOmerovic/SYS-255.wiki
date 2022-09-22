**To disable SSH:**

nano /etc/ssh/sshd_config

find in the file: "#PermitRootLogin no"

make that: "PermitRootLogin no"

type "systemctl restart sshd.service"

When you try to log in as root, it says access denied. Use command "cat /var/log/secure | grep "not met" to see the logs.