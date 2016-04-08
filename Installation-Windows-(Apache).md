#Installation on Windows
This tutorial will cover installation on a windows machine running [XAMPP](https://www.apachefriends.org/index.html). The current installed versions of server software are: 

```php 
 + Apache 2.4.4
 + PHP 5.5.9 (VC11 X86 32bit thread safe) + PEAR 
 ```

After going through the  [Webserver Configuration](web-server-configs), the setup will be as below, as this is apache 2 the file to edit was : 

```php 
C:\xampp\apache\conf\httpd.conf 
 ```
![Webserver Configuration](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-win/webserver-config.png )

## Downloading the Software 

Download the latest version of the Software from the github repository. i.e. [https://github.com/alienwithin/OWASP-mth3l3m3nt-framework](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/archive/master.zip) 

Extract these files to  the web root. The default web root for xampp on windows is : 

```php 
C:\xampp\htdocs
 ```
You may install this in the web root or install it in a sub folder.  For the purposes of this tutorial we will install in a subfolder called mth.  i.e. 

```php 
C:\xampp\htdocs\mth
 ```
## Configuring the install 

After Extracting the files in this folder, The first thing is giving the right permissions to the folders. Rightclick on them and ensure setting is as below for the folders listed. 

```php 
C:\xampp\htdocs\mth\tmp
C:\xampp\htdocs\mth\framework\data
 ```
![Configure Right Permissions](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-win/ensure-right-permissions.png )
If installed in the web root you are done with what you need to do. If you have it installed in a subfolder e.g. C:\xampp\htdocs\mth in our case . One more step. Edit .htaccess by uncommenting out the line with RewriteBase to reflect the root path for the application, this will be as shown below

![Configure Htaccess](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-win/configure-htaccess.png )

## First Run

Next Load the site on the address bar e.g. 

```php 
http://attacker.google.com

``` 

To login assuming our URL is http://attacker.google.com the administration portal will be : 

```php 
http://attacker.google.com/mth/cnc
 ```

The default credentials are : 

```php
username: mth3l3m3nt
password: mth3l3m3nt
 ```

Successful Installation should give you a dashboard as below and you may start using the framework . 

![Successful Installation](https://github.com/alienwithin/OWASP-mth3l3m3nt-framework/blob/master/documentation/images/installation-win/success-install-win.png)

Note: By Default the framework utilises the JIG database that is a flat file however if you love RDBMS it supports MySQL, MSSQL and PostgreSQL . This can be switched in the settings. 