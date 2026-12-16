
## Cockpit Oracle Linux ##

```bash
sudo dnf update -y
sudo dnf install cockpit -y
```
### config
```bash
sudo tee /etc/cockpit/cockpit.conf <<'EOF'
[WebService]
LoginTitle=CLIENTE ERP
LoginTo=false

AllowUnencrypted=true
ClientCertAuthentication=no

[Session]
IdleTimeout=15
EOF
```
### plugins
```bash
sudo dnf install cockpit-files

sudo tee /etc/yum.repos.d/cockpit-dockermanager.repo <<'EOF'
[cockpit-dockermanager]
name=Cockpit Docker Manager
baseurl=https://chrisjbawden.github.io/cockpit-dockermanager/yum/stable/
enabled=1
gpgcheck=0
metadata_expire=0
EOF

sudo dnf install -y dockermanager
```
### firewall
```bash
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --permanent --zone=public --add-service=cockpit
sudo firewall-cmd --permanent  --zone=public --add-port=9090/tcp
sudo firewall-cmd --reload
```

sudo firewall-cmd --list-ports
sudo firewall-cmd --reload

### banner login
```bash
sudo cp /home/sansix/Desktop/bg-plain.jpg /usr/share/cockpit/branding/fedora/bg-plain.jpg
sudo cp /home/sansix/Desktop/bg-login.jpg /usr/share/cockpit/branding/fedora/bg-login.jpg
sudo cp /home/sansix/Desktop/system-logo-white 

sudo tee -a /usr/share/cockpit/branding/fedora/branding.css <<'EOF'

html body.login-pf {
    background: url("bg-plain.jpg") no-repeat center center fixed;
    background-size: cover;
    background-color: #121214; /* cor exibida enquanto a imagem carrega */
}
EOF

systemctl restart cockpit
```


---

##  Cockpit  UBUNTU  ##

```bash
sudo apt update -y
sudo apt install cockpit -y
```
### config
```bash
sudo tee /etc/cockpit/cockpit.conf <<'EOF'
[WebService]
LoginTitle=CLIENTE ERP
LoginTo=false

AllowUnencrypted=true
ClientCertAuthentication=no

[Session]
IdleTimeout=15
EOF
```
### plugins
```bash
sudo apt install cockpit-files

echo "deb [trusted=yes arch=all] https://chrisjbawden.github.io/cockpit-dockermanager stable main" \
  | sudo tee /etc/apt/sources.list.d/cockpit-dockermanager.list


sudo apt update
sudo apt install dockermanager
```
### firewall
```bash
sudo ufw status numbered

# somente se ativo
sudo ufw allow 9090/tcp  comment 'Acesso restrito cockpit'
```

### banner login
```bash
sudo cp /home/sansix/Desktop/bg-plain.jpg /usr/share/cockpit/branding/ubuntu/bg-plain.jpg
sudo cp /home/sansix/Desktop/bg-login.jpg /usr/share/cockpit/branding/ubuntu/bg-login.jpg


sudo tee -a /usr/share/cockpit/branding/ubuntu/branding.css <<'EOF'

html body.login-pf {
    background: url("bg-plain.jpg") no-repeat center center fixed;
    background-size: cover;
    background-color: #121214; /* cor exibida enquanto a imagem carrega */
}
EOF


systemctl restart cockpit
```


