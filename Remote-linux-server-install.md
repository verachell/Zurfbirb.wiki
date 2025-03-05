## Set up Apache on your remote server

First, follow my tutorial for setting up a basic Apache server at https://github.com/verachell/Tutorial-Easy-customizable-Apache-server-setup-without-email and then come back here. The Apache setup tutorial will allow you to pick the level of security you want, so regardless whether you want a quick tryout of Zurfbirb or a long-term site, this tutorial has the info you need. It's also your choice whether or not to use a domain name.

Once you have done that, come back here.

**At this point,** you will have the control panel Webmin installed and you will have  an Apache server that is capable of serving a static html file in your non-privileged user's directory. 

You have a working apache server, but you need to add CGI ability to use Zurfbirb

## Adding CGI programming ability
This consists of a few steps that we will do: 

- Activating appropriate Apache modules and updating Apache configuration 
- Testing using a perl script (reason: perl is already built in to the Ubuntu and Debian system)
- Testing using a Ruby script

This allows us to check that we can do rudimentary CGI in ruby, before installing Zurfbirb. This ensures that any hiccups are ironed out along the way.

### Enable the appropriate Apache modules needed for CGI

Log into webmin as root

go to Webmin menu -> Servers -> Apache

Click on the tab at top labeled Global Configuration. Then click on Apache Module Configuration

Then add `cgi` by clicking on it (not cgid) AND also `rewrite`

Then click Enable Selected Modules and then Save

FYI - the other existing apache modules (which came with your default install) should be:

`access_compat, alias, auth_basic, authn_core, authn_file, authz_core, authz_host, authz_user, autoindex, deflate, dir, env, filter, mime, mpm_event, negotiation, reqtimeout, setenvif, status`

Restart Apache - in terminal: `systemctl restart apache2`

**Optional: If you are setting up a long term site** you will want some protection against too many concurrent connections - this will help protect against DOS and DDOS attacks. For a short tryout, you won't need this. In the modules as above, check that you have `mpm_event` enabled. Then in Webmin menu -> Tools -> File Manager, open the file `/etc/apache2/mods-enabled/mpm_event.conf`. Change the values as follows:
```
StartServers            10
MinSpareThreads         10
MaxSpareThreads         10
ThreadLimit             10
ThreadsPerChild         10
MaxRequestWorkers       80
MaxConnectionsPerChild  0
``` 
Restart Apache - in terminal: `systemctl restart apache2`

### Check global Apache directives 
In Webmin menu -> Servers -> Apache, click on virtual server, then Edit Directives.

Check that your `<Directory>` section looks like this. If any line(s) are missing, add it in and save. 
```
 Options +FollowSymLinks
 Require all granted
 AllowOverride All
```

If you made any changes in this section, then restart Apache - in terminal: `systemctl restart apache2`

### Update local Apache directives
In Webmin, either as the root user or the non-privileged user, using Tools -> File Manager navigate to the folder containing index.html

Create a new file called `.htaccess`

put this text in the file:
```
# DISABLE DIRECTORY INDEXES
Options -Indexes +ExecCGI

# Add CGI handlers
AddHandler cgi-script .pl .rb
# Disable ETags
<IfModule mod_headers.c>
	Header unset ETag
</IfModule>
FileETag None

# Only allow get, post and head methods (not options, delete, etc etc)
<LimitExcept GET POST HEAD>
deny from all
</LimitExcept>
```

_Tip: if after saving, you don’t see the `.htaccess` file in the directory, then (still in file manager) click on the settings gear icon at top right, then in Configuration Category drop down menu choose Advanced Options. Then set Show Hidden Files to Yes._

### Test with perl script
You have a working apache server, but you need to add CGI ability to use ZB. This consists of 2 steps: 1. Activating appropriate apache modules and updating apache configuration 2. Testing using a perl script (reason: perl is already built in to the ubuntu system).

Once steps 1 and 2 are completed, we will install ruby and check that we can do rudimentary cgi in ruby, before installing ZB

Activate CGI and rewrite modules in Apache

log into webmin as root

go to webmin menu ➜ Servers ➜ Apache

click on the tab at top labeled Global Configuration

then click on Apache Module Configuration

then add cgi by clicking on it (not cgid) AND also rewrite

then click enable selected modules and then save



FYI - the other existing apache modules (which came with your default install) should be:

access_compat, alias, auth_basic, authn_core, authn_file, authz_core, authz_host, authz_user, autoindex, deflate, dir, env, filter, mime, mpm_event, negotiation, reqtimeout, setenvif, status

Update global apache directives

go to webmin menu ➜ Servers ➜ Apache

click on virtual server, then Edit Directives.

In the <directory> section, add 

AllowOverride All

then save. 

the above command will allow you to put certain directives locally (in a .htaccess file) instead of in the apache configuration. This will become convenient later, especially as you won’t need to restart the server when you change your local directives.

then restart apache webserver (hopefully for the last time!)

Update local apache directives

in webmin, either as the root user or the non-privileged user, using Tools ➜ File Manager navigate to the folder containing index.html



Create a new file called .htaccess

put this text in the file:



# DISABLE DIRECTORY INDEXES

Options -Indexes +ExecCGI

# Add CGI handlers

AddHandler cgi-script .pl .rb

# Disable ETags

<IfModule mod_headers.c>

	Header unset ETag

</IfModule>

FileETag None

# Only allow get, post and head methods (not options, delete, etc etc)

<LimitExcept GET POST HEAD>

deny from all

</LimitExcept>



NOTE: if after saving, you don’t see the .htaccess file in the directory, then (still in file manager) click on the settings gear icon at top right, then in Configuration Category drop down menu choose Advanced Options. Then set Show Hidden Files to Yes. 

### Test with perl script
Still in the same directory as index.html and .htaccess, create a new file called `test.pl` and put these contents in the file:
```
#!/usr/bin/perl
print "Content-type: text/html\n\n";
print "<!doctype html>";
print "<h1>Perl</h1>";
print "Hello, World.";
```

Note: in the line print "Content-type: text/html\n\n"; you do need the 2 newlines between the headers and the html content

Now, if you navigate the browser window to `your.server.ip.address/test.pl` you will likely get an error message such as Internal Server Error. This is because your perl file doesn't have execute permissions for the Apache user (in fact, it doesn't have execute perms at all). _Tip: If you see the raw code displayed on the page instead, you have a problem with your `.htaccess` file - go back to the previous step, double check all spelling, check that .htaccess is located in the correct directory (the same one that index.html is in) - and restart Apache._

If, as is likely, you got the Internal Server Error message when looking at your site, ensure you are logged into Webmin as the non-privileged user and go to Webmin menu -> Tools -> Terminal

Navigate to your test.pl file e.g. 

`cd public_html`

`cd example` (or whatever you called your site directory)

`ls -alt`

You will see there are no execute perms on `test.pl` , which we want to add for other. Type:

`chmod o+x test.pl`

Now reload the page in your browser window e.g. `your.server.ip.address/test.pl`

It should just work and display the text. Congratulations! You now have CGI ability for perl.

Next, we want to get CGI ability for ruby, which is critical before installing Zurfbirb.
