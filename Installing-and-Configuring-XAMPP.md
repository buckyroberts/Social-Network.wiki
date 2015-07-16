**First, we need to install and configure XAMPP so that we have a local environment for development.**

***

### Step 1

Download and install XAMPP from [the official XAMPP website](https://www.apachefriends.org/index.html).
* XAMPP is installed using a simple wizard
* Keep all of the default settings during installation

![](http://i.imgur.com/jK0Xeon.png)

***

### Step 2

After XAMPP is installed, open the file `C:\xampp\apache\conf\extra\httpd-vhosts.conf` 

![](http://i.imgur.com/mvwnGfi.png)

***

### Step 3

Add the following code snippet to the bottom.
* This tells XAMPP that when we go to developers.thenewboston.com in our browser, take us to this folder

```
## Custom configuration

NameVirtualHost *:80

<VirtualHost *:80>
	DocumentRoot "C:/xampp/htdocs"
	ServerName localhost
</VirtualHost>

<VirtualHost *:80>
	DocumentRoot "C:/xampp/htdocs/thenewboston-Social-Network"
	ServerName developer.thenewboston.com
</VirtualHost>
```

![](http://i.imgur.com/0oC326P.png)

***

XAMPP is now installed and setup properly. You are now ready to [edit your Windows host file](https://github.com/thenewboston-developers/thenewboston-Social-Network/wiki/Edit-Windows-Host-File).