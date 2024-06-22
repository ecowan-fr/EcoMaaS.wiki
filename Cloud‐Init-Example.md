Cloud-Init Examples:

For Linux Side, it enable Password login so that the CLient can login without SSH Key
# Windows
```
#cloud-config
users:
  -
    name: ecowan
    gecos: 'Ecowan'
    primary_group: Administrateurs
    groups: 'Utilisateurs du Bureau à distance'
    passwd: $PSSWD
    inactive: False
```

# Ubuntu / Debian
```
#cloud-config

runcmd:
  - sed -i 's/^PasswordAuthentication.*$/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/60-cloudimg-settings.conf 
  - sed -i 's/^PasswordAuthentication.*$/PasswordAuthentication yes/' /etubuntuc/ssh/sshd_config 
  - systemctl restart sshd

users:
  - default
  - name: ecowan
    passwd: "$PHASH"
    shell: /bin/bash
    lock-passwd: false
    ssh_pwauth: True
    chpasswd: { expire: False }
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin

```
# Cent OS
```
#cloud-config

runcmd:
  - sed -i 's/^PasswordAuthentication.*$/PasswordAuthentication yes/' /etc/ssh/sshd_config
  - systemctl restart sshd


users:
  - default
  - name: ecowan
    passwd: "$PHASH"
    shell: /bin/bash
    lock-passwd: false
    ssh_pwauth: True
    chpasswd: { expire: False }
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
```
# VMware ESXi
Doesn't work for now 
The default username is root and the default password is set to password123!