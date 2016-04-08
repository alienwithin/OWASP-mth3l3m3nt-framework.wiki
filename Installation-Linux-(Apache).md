# Installation on Linux (Kali) 
##Pre-Flight Check
This tutorial will cover installation on Kali 2.0. The current Installed versions of Software are: 

```
Server version: Apache/2.4.10 (Debian)
Server built:   Aug  1 2015 20:53:57

PHP 5.6.14-0+deb8u1 (cli) (built: Oct  4 2015 16:13:10) 
Copyright (c) 1997-2015 The PHP Group
Zend Engine v2.6.0, Copyright (c) 1998-2015 Zend Technologies
with Zend OPcache v7.0.6-dev, Copyright (c) 1999-2015, by Zend Technologies
```

After going through the  [Webserver Configuration](WebServer-Configuration), the setup will be as below, as this is apache 2 the file to edit was : 

```php 
 /etc/apache2/apache2.conf 
 ```
![Check Apache 2 Configuration](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-kali/webserver-config.png)

## Downloading the Software 

Download the latest version of the Software from the github repository. i.e. [https://github.com/alienwithin/OWASP-mth3l3m3nt-framework](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/archive/master.zip) 

Extract these files to  the web root. The default web root for kali linux is : 

```php 
/var/www/html/
 ```
This from a commandline perspective would be as below : 

![Downloading and Unzipping](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-kali/downloading-unzipping.png)

If you would like it installed in the Webroot you may move the files after the steps above to the webroot. 

```php
 cd OWASP-mth3l3m3nt-framework-master/
mv * /var/www/html
 ``` 
If you want it to remain in a sufolder but rename it the command would be : 

```php 
 mv OWASP-mth3l3m3nt-framework-master/ NewFolderName/
 ```
## Configuring the install 

The first thing is giving the right permissions to the folders. Currently since we have done this as root it is proper to give the rights to the Apache user. The easiest way to do this is : 

```php  
chown -R www-data:www-data /var/www/html
 ```
next we configure writeable folders to be writeable. We can do this with the commands below: 

```php 
chmod -R 0777 tmp/
chmod -R 0777 res/
chmod -R 0777 framework/data/
chmod -R 0777 incoming/
chmod -R 0777 scripts/
 ``` 
If installed in the web root you are done with what you need to do. If you have it installed in a subfolder e.g. /var/www/html/install-new/ . One more step. Edit .htaccess by uncommenting out the line with RewriteBase to reflect. 

```php 
RewriteBase yourSubFolder
 ```
This could be something as below considering our install-new/ subfolder. 

![Install in a subfolder](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-kali/install-sub-folder.png)

## First Run

Next Load the site on the address bar e.g. 

```php 
http://owasp.mth3l3m3ntframework.com

``` 

To login assuming our URL is http://owasp.mth3l3m3ntframework.com the administration portal will be : 

```php 
http://owasp.mth3l3m3ntframework.com/cnc
 ```

The default credentials are : 

```php
username: mth3l3m3nt
password: mth3l3m3nt
 ```

Successful Installation should give you a dashboard as below and you may start using the framework . 

![Successful Installation](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-kali/success-install.png)

Note: By Default the framework utilises the JIG database that is a flat file however if you love RDBMS it supports MySQL, MSSQL and PostgreSQL . This can be switched in the settings. 
