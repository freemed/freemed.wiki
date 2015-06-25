## RDS Database Instance

 * Set up parameter group : http://www.percona.com/blog/2014/07/02/using-mysql-triggers-and-views-in-amazon-rds/

## AWS Application Instance

### Prerequisites

*Remember to add "contrib" to the groups in ```/etc/apt/sources.list```, otherwise certain packages will not install.*

As root:

```
apt-get update
apt-get -y install git mysql-client-5.5 php5-mysql apache2 libapache2-mod-php5 libxml-parser-perl libtext-iconv-perl djvulibre-bin netpbm graphicsmagick-imagemagick-compat cups-common cups-client openjdk-6-jdk php5-cgi php5-gd php5-curl poppler-utils bzip2 pdfjam php5-cli ghostscript dcmtk gettext texinfo ant make unzip maven2 php5-dev re2c msttcorefonts
( cd /usr/lib ; wget -c https://services.gradle.org/distributions/gradle-2.2.1-bin.zip ; unzip gradle-2.2.1-bin.zip )
```

## Get / setup software

As root:

```
cd /usr/share/
git clone git://github.com/freemed/freemed.git
git clone git://github.com/freemed/remitt.git
chown -Rf www-data:www-data freemed
( cd /etc/apache2/conf.d; ln -s /usr/share/freemed/doc/freemed.apache.conf . )
( cd /usr/share/freemed/locale; make )
/usr/sbin/a2enmod php5

# Set up my.cnf file for import
echo '[mysql]' >> /etc/my.cnf
echo 'local-infile' >> /etc/my.cnf

# rlib
apt-get -y install libmysqlclient15-dev php5-dev libxml2-dev libglib2.0-dev pkg-config libgd2-noxpm-dev
wget -c http://downloads.sourceforge.net/rlib/rlib-1.3.7.tar.gz
wget -c --no-check-certificate https://gist.githubusercontent.com/jbuchbinder/4035502/raw/e2ce39da942ca5aee36d06c801b0933424889db0/rlib-1.3.7-storedprocedure.diff -O rlib-1.3.7-storedprocedure.diff
tar zxvf rlib-1.3.7.tar.gz
cd rlib-1.3.7
patch -p1 < ../rlib-1.3.7-storedprocedure.diff
./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var --disable-python
make all && make install

# Set up cache
cd
git clone https://github.com/NewEraCracker/eaccelerator
cd eaccelerator
phpize5 && ./configure --with-eaccelerator-userid=www-data && make all
D=$( make install | grep Install | cut -d/ -f5 )
perl -pi -e 's/httpd/apache2/' eaccelerator.ini
perl -pi -e "s/php4/php5\/$D/" eaccelerator.ini
cp -v eaccelerator.ini /etc/php5/apache2/conf.d/
/etc/init.d/apache2 reload

cd /usr/share/freemed/
./scripts/configure-settings.php
# When you run this script it will ask you for your FreeMED Installation name, etc.
./scripts/install.php
mkdir -p data/cache && chown www-data data/cache -Rf
cd ui/gwt && make
```
