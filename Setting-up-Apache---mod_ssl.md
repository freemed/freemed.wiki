## External links

 * Apache Foundation HOWTO : http://httpd.apache.org/docs/2.0/ssl/ssl_howto.html
 * Client Certs with Apache : http://www.garex.net/apache/
 * Client Cert Authentication : http://www.impetus.us/~rjmooney/projects/misc/clientcertauth.html

## Creating a self-signed certificate

```
 #!/bin/bash
 #
 #     mkcert-apache2.sh
 #     jeff@freemedsoftware.org
 #
 
 HERE=`pwd`
 
 cd /tmp
 mkdir cert
 cd cert
 
 openssl req -new > new.cert.csr
 openssl rsa -in privkey.pem -out new.cert.key
 openssl x509 -in new.cert.csr -out new.cert.cert -req -signkey new.cert.key -days 10000
 sudo cp new.cert.cert /etc/apache2/ssl/server.crt
 sudo cp new.cert.key /etc/apache2/ssl/server.key
 
 sudo /etc/init.d/apache2 restart
 
 cd "$PWD"
```

## Generating keys for cacert.org

**NOTE**: To use these keys, clients must install the root cert for cacert.org. available here
 * Class 1 : http://www.cacert.org/certs/root.crt
 * Class 3 : http://www.cacert.org/certs/class3.crt
Both certificates should be installed.

 * Use the following commands to generate a CSR (certificate request):
```
  openssl genrsa -out /etc/apache2/ssl/server.key 1024
  openssl req -new -key /etc/apache2/ssl/server.key -subj /CN=HOSTNAMEGOESHERE -out /etc/apache2/ssl/server.csr
```
 * Visit https://secure.cacert.org/account.php?id=10 and paste in the text of the CSR file you just generated.
 * CAcert will return a file, which should be saved as ```/etc/apache2/ssl/server.pem```

## Setup Apache2 for mod_ssl

 * Symlink in the SSL configuration files
```
 ( cd /etc/apache2/mods-enabled; sudo ln -s ../mods-available/ssl* . )
```
 * Make sure ```/etc/apache2/ports.conf``` has the following line:
```
 Listen 443
```
 * Edit /etc/apache2/site-enabled/000-default, and change
```
 NameVirtualHost *
 NameVirtualHost *
 <VirtualHost *>
```
to
```
 NameVirtualHost *:80
 NameVirtualHost *:443
 <VirtualHost *:80>
```
 * Add the following line to somewhere in the VirtualHost clause:
```
 RedirectPermanent /freemed/ https://sitename.com/freemed/
```
 * Add the following lines at the bottom of 000-default:
```
 <VirtualHost *:443>
         ServerName      sitename.com
         ServerAdmin     webmaster@localhost
 
         DocumentRoot    /var/www/
         <Directory /var/www/>
                 AllowOverride All
         </Directory>
 
         ServerSignature on
         SSLEngine       on
         SSLCertificateFile      /etc/apache2/ssl/sitename.crt
         SSLCertificateKeyFile   /etc/apache2/ssl/sitename.key
 </VirtualHost>
```
 * Reload apache:
```
 /etc/init.d/apache2 restart
```