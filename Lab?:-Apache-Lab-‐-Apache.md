Lab assumes a functional state for Web (Rocky Linux)

To begin, we'll install the http daemon

sudo dnf install httpd 

Next, we'll open the firewall for ports 80 (HTTP) and 443 (HTTPS)

sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --permanent --zone=public --add-service=https
sudo firewall-cmd --reload

then run

sudo systemctl start httpd