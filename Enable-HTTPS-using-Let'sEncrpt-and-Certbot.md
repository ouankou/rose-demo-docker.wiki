
## 1. Apache2
```bash
sudo apt install apache2
```

To route the access to proper services, some Apache modules must be enabled.
```bash
sudo a2enmod proxy
sudo a2enmod proxy_http
```
https://www.digitalocean.com/community/tutorials/how-to-use-apache-as-a-reverse-proxy-with-mod_proxy-on-ubuntu-16-04

## 2. Certbot

https://certbot.eff.org/lets-encrypt/ubuntufocal-apache