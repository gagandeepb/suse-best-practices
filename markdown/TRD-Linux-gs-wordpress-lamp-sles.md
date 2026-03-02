# WordPress on LAMP on SUSE Linux Enterprise Server

## Scope
The [LAMP](https://en.wikipedia.org/wiki/LAMP_(software_bundle)) stack, while simple, is **ubiquitous**. 
Its popularity in demos and tutorials all over the Internet to introduce a new concept or explain a complex one is like no other. 
This guide details how to install and configure [MariaDB](https://mariadb.org/), [Apache](https://httpd.apache.org/), [PHP](https://www.php.net/) on [SUSE Linux Enterprise Server](https://www.suse.com/products/server/) to compose the [LAMP](https://en.wikipedia.org/wiki/LAMP_(software_bundle)) stack. 
To demonstrate the LAMP stack is functional, [WordPress](https://wordpress.com) will be installed and configured to use the stack. 
The audience is expected to have a basic familiarity of Linux and be comfortable using the command line interface. 
The result is not intended for production scenarios but rather for **workshops** or **demos**.

### The LAMP stack

The term LAMP stands for the components:

* ***L***inux - SUSE Linux Enterprise Server Operating System
* ***A***pache - HTTP Server
* ***M****ySQL / **M***ariaDB - Relational Database
* ***P****HP / **P****ython / **P***erl - Programming Language

The below graphic roughly visualizes what the stack looks like when completed.

![title=WordPress LAMP stack architecture](TRD-wordpress-on-lamp-on-sles_one-tier.png)

### MariaDB and MySQL

Starting with SUSE Linux Enterprise Server 12, MySQL has been [replaced](https://www.suse.com/releasenotes/x86_64/SUSE-SLES/12/#fate-316482) with MariaDB. 
MariaDB’s client protocol is "wire" compatible with MySQL’s protocol and in most scenarios even the data files are binary compatible. 
For our purposes, MariaDB will work fine (and still spells LAMP!). For more information, visit [MariaDB versus MySQL: Compatibility](https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/).

## Preinstallation / prerequisites

### System requirements

* CPU with 1 core
* AMD64/Intel 64 architecture
* 2 GB disk space
* 2 GB RAM
* an [installation](https://documentation.suse.com/sles/15-SP3/single-html/SLES-installation/#article-installation) of SUSE Linux Enterprise Server

**📌 NOTE**\
These requirements cover a minimal installation. Adapt as needed to cover your use case.

### Registering the server

Before starting, ensure your SUSE Linux Enterprise Server instance is registered by following this [knowledge base article](https://www.suse.com/support/kb/doc/?id=000018564) to enable access to repositories. 
If you are using one of SUSE’s "pay-as-you-go" respective "on-demand" images on one of the public cloud providers, you may omit this step.

### Refreshing repositories
1. Prior to starting the installation, refresh your repositories to ensure you have the latest packages to install.

sudo zypper update --no-confirm

Refreshing service 'Basesystem_Module_15_SP3_x86_64'.
Refreshing service 'SUSE_Linux_Enterprise_Server_15_SP3_x86_64'.
Refreshing service 'Server_Applications_Module_15_SP3_x86_64'.
Loading repository data...
Reading installed packages...
Resolving package dependencies...
...

## Installing and configuring the components

### Setting up MariaDB
Start with the MariaDB installation. This includes verifying a successful installation, starting up MariaDB, and creating a database along with an associated user for WordPress to use. 
MariaDB will store all the data in your WordPress application.

1. Install the MariaDB package. The `--no-confirm` option bypasses the user confirmation to install.

+
sudo zypper install --no-confirm mariadb
+

+
```bash
Refreshing service 'Basesystem_Module_15_SP3_x86_64'.
Refreshing service 'SUSE_Linux_Enterprise_Server_15_SP3_x86_64'.
Refreshing service 'Server_Applications_Module_15_SP3_x86_64'.
Loading repository data...
Reading installed packages...
Resolving package dependencies...

The following 9 NEW packages are going to be installed:
  libJudy1 libmariadb3 libpq5 mariadb mariadb-client mariadb-errormessages psqlODBC python3-mysqlclient unixODBC

The following 2 recommended packages were automatically selected:
  mariadb psqlODBC

9 new packages to install.
Overall download size: 23.7 MiB. Already cached: 0 B. After the operation, additional 171.2 MiB will be used.
Continue? [y/n/v/...? shows all options] (y): y
Retrieving package libmariadb3-3.1.13-3.30.1.x86_64                                                                                             (1/9), 132.3 KiB (354.9 KiB unpacked)
...
```
+

1. Enable MariaDB to start automatically on boot (optional).

+
sudo systemctl enable mariadb
+

+
Created symlink /etc/systemd/system/mysql.service → /usr/lib/systemd/system/mariadb.service.
Created symlink /etc/systemd/system/multi-user.target.wants/mariadb.service → /usr/lib/systemd/system/mariadb.service.
+

1. Start MariaDB.

   sudo systemctl start mariadb
2. Check to see that MariaDB actually started. The `Active` output field should read `active(running)`.

+
```bash
sudo systemctl status mariadb
```

+
```bash
● mariadb.service - MariaDB database server
   Loaded: loaded (/usr/lib/systemd/system/mariadb.service; disabled; vendor preset: disabled)
   Active: active (running) since Fri 2021-07-02 01:55:22 UTC; 7s ago
     Docs: man:mysqld(8)
           https://mariadb.com/kb/en/library/systemd/
  Process: 26513 ExecStartPre=/usr/lib/mysql/mysql-systemd-helper upgrade (code=exited, status=0/SUCCESS)
  Process: 26447 ExecStartPre=/usr/lib/mysql/mysql-systemd-helper install (code=exited, status=0/SUCCESS)
 Main PID: 26519 (mysqld)
   Status: "Taking your SQL requests now..."
    Tasks: 30
   CGroup: /system.slice/mariadb.service
           └─26519 /usr/sbin/mysqld --defaults-file=/etc/my.cnf --user=mysql
```
+

1. Verify you can connect to MariaDB with the `mariadb` client. The `-u` flag selects the user to log in as. 
Use the `root` user since no other users exist yet (except the default user discussed [below](#default-user)). 
The `MariaDB [(none)]>` prompt indicates you are now in the [MariaDB shell](https://mariadb.com/kb/en/mysql-command-line-client/) with no default database, hence "none". 

+
```bash
mariadb -u root
```
+

+
```bash
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 3
Server version: 10.5.11-MariaDB MariaDB package

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> 
```
+

1. <a name="default-user"></a>The MariaDB installation comes with a pesky default user that can mask login attempts from other users from localhost. 
While still in the MariaDB shell, remove this user.

+
```sql
DROP USER ''@localhost;
```
+

For example:
+
```sql
MariaDB [(none)]> DROP USER ''@localhost;
Query OK, 0 rows affected (0.003 sec)
```
+

1. Now create a database for WordPress and a corresponding user. Replace `password` with your own password. Exit the MariaDB shell when completed.

+
```sql
CREATE DATABASE IF NOT EXISTS wordpress;
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress' IDENTIFIED BY 'password';
exit;
```
+

For example:
+
```sql
MariaDB [(none)]> CREATE DATABASE IF NOT EXISTS wordpress;
Query OK, 1 row affected (0.000 sec)

MariaDB [(none)]> GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress' IDENTIFIED BY 'password';
Query OK, 0 rows affected (0.003 sec)

MariaDB [(none)]> exit
Bye
```

1. Verify you can connect as the WordPress user. Replace `password` with your own password.

+
mariadb -u wordpress -p wordpress
+

+
```sql
Enter password: 
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 4
Server version: 10.5.11-MariaDB MariaDB package

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [wordpress]>
```
+

1. You have completed the MariaDB section. Exit the MariaDB shell.

+
exit
+

For example:
+
```sql
MariaDB [wordpress]> exit
Bye
```
+

### Setting up Apache HTTP server

Next, set up the Apache server. Apache server is used to host and serve the WordPress content. In this section, you will install Apache server and configure it to start on boot.

1. Install the apache2 package.

   ```bash
   zypper install --no-confirm apache2
   ```

+
```bash
Refreshing service 'Basesystem_Module_15_SP3_x86_64'.
Refreshing service 'SUSE_Linux_Enterprise_Server_15_SP3_x86_64'.
Refreshing service 'Server_Applications_Module_15_SP3_x86_64'.
Refreshing service 'Web_and_Scripting_Module_15_SP3_x86_64'.
Loading repository data...
Reading installed packages...
Resolving package dependencies...

The following 2 NEW packages are going to be installed:
  apache2 apache2-prefork

2 new packages to install.
Overall download size: 1.6 MiB. Already cached: 0 B. After the operation, additional 4.9 MiB will be used.
Continue? [y/n/v/...? shows all options] (y): y
Retrieving package apache2-2.4.43-3.22.1.
...
```
+

1. Enable the `apache2` service to start on boot (optional).

   ```bash
   systemctl enable apache2
   ```

+
```bash
Created symlink /etc/systemd/system/httpd.service → /usr/lib/systemd/system/apache2.service.
Created symlink /etc/systemd/system/apache.service → /usr/lib/systemd/system/apache2.service.
Created symlink /etc/systemd/system/multi-user.target.wants/apache2.service → /usr/lib/systemd/system/apache2.service.
```
+

### Setting up PHP

With Apache installed, continue with PHP. WordPress is written in PHP as the main scripting language which in conjunction with the Apache PHP module enables rendering HTML pages for browsers to display. 
This section details how to enable the [_Web and Scripting Module_](https://documentation.suse.com/sles/15-SP2/html/SLES-all/art-modules.html#sec-modules-what-modules), install PHP, install the Apache PHP module, and finally configure Apache to handle PHP files.

1. First, you need the _Web and Scripting Module_ which is included with your SUSE Linux Enterprise Server subscription. 
The _Web and Scripting Module_ contains common tools such as php, python, node.js for hosting Web applications. `SUSEConnect` allows you to enable this module. 
The `--product` option configures the module. Substitute it with your specific SUSE Linux Enterprise Server version, `{sles_version}` and system architecture, `{architecture}`.

+
```bash
> sudo SUSEConnect --product sle-module-web-scripting/{sles_version}/{architecture}
```
+

For example:
+
```bash
sudo SUSEConnect --product sle-module-web-scripting/15.3/x86_64
```
+

+
```bash
Registering system to SUSE Customer Center

Updating system details on https://scc.suse.com ...

Activating sle-module-web-scripting 15.3 x86_64 ...
-> Adding service to system ...
-> Installing release package ...

Successfully registered system
```
+

1. Now install PHP and the Apache PHP module which will be needed later on.

+
```bash
sudo zypper install -y php php-mysql php-zlib apache2-mod_php7
```
+

+
```bash
Refreshing service 'Basesystem_Module_15_SP3_x86_64'.
Refreshing service 'SUSE_Linux_Enterprise_Server_15_SP3_x86_64'.
Refreshing service 'Server_Applications_Module_15_SP3_x86_64'.
Refreshing service 'Web_and_Scripting_Module_15_SP3_x86_64'.
Loading repository data...
Reading installed packages...
Resolving package dependencies...

The following 13 NEW packages are going to be installed:
  apache2-mod_php7 php7 php7-ctype php7-dom php7-iconv php7-json php7-mysql php7-pdo php7-sqlite php7-tokenizer php7-xmlreader php7-xmlwriter php7-zlib

The following 8 recommended packages were automatically selected:
  php7-ctype php7-dom php7-iconv php7-json php7-sqlite php7-tokenizer php7-xmlreader php7-xmlwriter

The following 3 packages are suggested, but will not be installed:
  php7-gd php7-gettext php7-mbstring

13 new packages to install.
Overall download size: 3.7 MiB. Already cached: 0 B. After the operation, additional 20.5 MiB will be used.
Continue? [y/n/v/...? shows all options] (y): y
...

```
+

1. Test your PHP installation.

+
```bash
php --version
```

+
```bash
PHP 7.4.6 (cli) ( NTS )
Copyright (c) The PHP Group
Zend Engine v3.4.0, Copyright (c) Zend Technologies
```
+

1. Enable the Apache PHP module with `a2enmod`.

   ```bash
   a2enmod php7
   ```
2. Associate PHP files with the `application/x-httpd-php` content type so that PHP files are rendered on the client.

   ```bash
   echo -e "AddType application/x-httpd-php .php\n" >> /etc/apache2/mod_mime-defaults.conf
   ```

### Setting up WordPress

The final component in your stack is WordPress. This section explains where to download and how to install and configure WordPress to connect to MariaDB.

1. First, download WordPress.

+
```bash
curl -L https://wordpress.org/latest.zip -o /opt/wordpress_latest.zip
```
+

+
```bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 15.7M  100 15.7M    0     0  3209k      0  0:00:05  0:00:05 --:--:-- 3510k
```
+

1. Extract the zip file.

   ```bash
   unzip /opt/wordpress_latest.zip -d /opt
   ```

+
```bash
Archive:  /opt/wordpress_latest.zip
   creating: /opt/wordpress/wordpress/
  inflating: /opt/wordpress/wordpress/xmlrpc.php  
  inflating: /opt/wordpress/wordpress/wp-blog-header.php  
  inflating: /opt/wordpress/wordpress/readme.html  
...
```
+

1. By default Apache serves documents from `/srv/www/htdocs`, so move the WordPress contents there.

   ```bash
   mv wordpress/* /srv/www/htdocs/
   ```
2. Create a copy of the `wp-config` PHP configuration file. Apply your installation-specific settings.

   ```bash
   cp /srv/www/htdocs/wp-config-sample.php /src/www/htdocs/wp-config.php
   ```
3. Now update the configuration with the database setttings. Replace `password` with your password.

   ```bash
   sed -i 's/database_name_here/wordpress/' /srv/www/htdocs/wp-config.php
   sed -i 's/username_here/wordpress/' /srv/www/htdocs/wp-config.php
   sed -i 's/password_here/password/' /srv/www/htdocs/wp-config.php
   ```

### Configuring `firewalld`

You may need to open port 80 on the firewall to allow clients to connect to Apache. If you are not using a firewall, or if it is disabled, skip this section.

1. To check if [firewalld](https://firewalld.org/) (firewall service) is running, use `systemctl`.

+
```bash
systemcl status firewalld
```
+

If no firewall service is found, proceed to the next section.
+
```bash
Unit firewalld.service could not be found.
```
+

Otherwise, if it is running as shown below, continue to the next step to open port 80.
+
```bash
● firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: disabled)
     Active: active (running) since Fri 2021-10-29 19:10:33 PDT; 28min ago
       Docs: man:firewalld(1)
   Main PID: 858 (firewalld)
      Tasks: 2
     CGroup: /system.slice/firewalld.service
             └─858 /usr/bin/python3 /usr/sbin/firewalld --nofork --nopid

Oct 29 19:10:31 localhost systemd[1]: Starting firewalld - dynamic firewall daemon...
Oct 29 19:10:33 localhost systemd[1]: Started firewalld - dynamic firewall daemon.
```
+

1. Add the HTTP service to the firewall permanently.

   ```bash
   firewall-cmd --permanent --add-service http
   ```

+
```bash
You''re performing an operation over default zone ('external'),
but your connections/interfaces are in zone 'docker' (see --get-active-zones)
You most likely need to use --zone=docker option.

success
```
+

1. Reload the firewall to apply the changes.

+
```bash
firewall-cmd --reload
```
+

+
```bash
success
```
+

### Starting the system

1. Everything should be configured now. Start the Apache server.

   ```bash
   systemctl start apache2
   ```
2. Open a browser with your server IP or host name at http://`hostname`. If the installation was successful, you should be presented with the WordPress installation page. 

![title=WordPress Installation Page](TRD-wordpress-on-lamp-on-sles_wordpress-installation-page.png)

## Two-tier architecture

You can create a two-tier architecture and separate the database server from the application server as shown in the graphic below:

![title=Two-Tier WordPress LAMP stack](TRD-wordpress-on-lamp-on-sles_two-tier.png)

Only a few additional steps are needed to do so. As before, ensure both servers are [registered](#registering-the-server) before starting.

### Database server

On the database server, make the following changes:

1. Repeat the previous steps for [Setting up MariaDB](#setting-up-mariadb).
2. MariaDB binds only to the loopback interface by default. Change it to bind to all addresses.

   ```bash
   sed -i 's/= 127.0.0.1/= 0.0.0.0/' /etc/my.cnf
   ```
3. Restart MariaDB so it picks up the changes.

   ```bash
   systemctl restart mariadb
   ```
4. Open port 3306 (default for MariaDB) to enable the clients to connect. Skip this step if you are not using a firewall.

+
```bash
firewall-cmd --add-port 3306/tcp --permanent
```
+

+
```bash
success
```
+

### Application server

On the application server, perform the following steps:

1. Verify the application server has connectivity to MariaDB on the database server.

   ```bash
   nc -vz ${ip of database server} 3306
   ```

For example:
+
```bash
>  nc -vz 10.0.0.40 3306
Connection to 10.0.0.40 3306 port [tcp/mysql] succeeded!
```
+

1. Then repeat the previous steps as explained in [Setting up Apache HTTP server](#setting-up-apache-http-server), [Setting up PHP](#setting-up-php), [Setting up WordPress](#setting-up-wordpress) and in [Configuring `firewalld`](#configuring-`firewalld`).
2. One additional step is required to point WordPress at the database server. Replace `application_server_ip` with the IP address of your MariaDB server.

+
```bash
sed -i "s/'DB_HOST', 'localhost'/'DB_HOST', '${application_server_ip}'/" /srv/www/htdocs/wp-config.php
```
+

For example:
+
```bash
> sed -i "s/'DB_HOST', 'localhost'/'DB_HOST', '10.0.0.40'/" /srv/www/htdocs/wp-config.php
```

1. Visit http://`application_server_ip` with a browser to check if your setup was successful.

## Appendix

### Debugging WordPress

1. If you need to diagnose why a WordPress page will not load, it can be insightful to enable WordPress debugging.
To enable WordPress debugging, set `WP_DEBUG` to `true` in `wp-config.php`:

+
```bash
sed -i "s/'WP_DEBUG', false/'WP_DEBUG', true/" /srv/www/htdocs/wp-config.php
```

Then reload the page. This will enable printing the output of PHP errors and warnings on the page. 
In the example below, an incorrect password was used which caused MariaDB to return an error to the PHP client.
With debugging enabled, the error message can be viewed without accessing the server directly. 

![title=WordPress on LAMP Debugging](TRD-wordpress-on-lamp-on-sles_debugging.png)

For more details on further WordPress debugging, see [WordPress debugging](https://wordpress.org/support/article/debugging-in-wordpress/).
+

1. To revert WordPress debugging, simply set `WP_DEBUG` back to `false`.

+
```bash
sed -i "s/'WP_DEBUG', true/'WP_DEBUG', false/" /srv/www/htdocs/wp-config.php
```
+

### References
For more information, visit the links below: 

* [LAMP (software bundle)](https://en.wikipedia.org/wiki/LAMP_%28software_bundle%29)
* [LAMP Stack explained](https://www.ibm.com/cloud/learn/lamp-stack-explained)
* [webopedia LAMP](https://www.webopedia.com/definitions/lamp/)
* [How to install wordpress](https://wordpress.org/support/article/how-to-install-wordpress)
* [WordPress debugging](https://wordpress.org/support/article/debugging-in-wordpress/)
* [MariaDB shell](https://mariadb.com/kb/en/mysql-command-line-client)
* [Compiling and Installing Apache](http://httpd.apache.org/docs/current/install.html)
* [Installing MariaDB with zypper](https://mariadb.com/kb/en/installing-mariadb-with-zypper/)
* [SLES 12 Release Notes](https://www.suse.com/releasenotes/x86_64/SUSE-SLES/12/#fate-316482)
* [MariaDB vs MySQL Compatibility](https://mariadb.com/kb/en/mariadb-vs-mysql-compatibility/)
* [SLES 15 - Masquerading and Firewalls](https://documentation.suse.com/sles/15-SP1/html/SLES-all/cha-security-firewall.html)
* [Modules for the SUSE Linux Enterprise Product Family](https://documentation.suse.com/sles/15-SP2/html/SLES-all/art-modules.html#sec-modules-what-modules)
* [firewalld](https://firewalld.org/)

<?pdfpagebreak?>

## Legal notice

<?pdfpagebreak?>

oc[]
