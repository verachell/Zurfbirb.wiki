## Set up Apache on your remote server

First, follow my tutorial for setting up a basic Apache server at https://github.com/verachell/Tutorial-Easy-customizable-Apache-server-setup-without-email and then come back here. The Apache setup tutorial will allow you to pick the level of security you want, so regardless whether you want a quick tryout of Zurfbirb or a long-term site, this tutorial has the info you need. It's also your choice whether or not to use a domain name.

Once you have done that, come back here.

**At this point,** you will have the control panel Webmin installed and you will have  an Apache server that is capable of serving a static html file in your non-privileged user's directory. 

You have a working apache server, but you need to add CGI ability to use Zurfbirb

## Adding CGI programming ability
This consists of 2 steps: 

1. Activating appropriate apache modules and updating apache configuration 
2. Testing using a perl script (reason: perl is already built in to the Ubuntu and Debian system).

Once steps 1 and 2 are completed, we will install ruby and check that we can do rudimentary CGI in ruby, before installing Zurfbirb. This ensures that any hiccups are ironed out along the way.

### Activate the appropriate Apache modules needed for CGI

Log into webmin as root

go to Webmin menu ➜ Servers ➜ Apache

Click on the tab at top labeled Global Configuration. Then click on Apache Module Configuration

Then add `cgi` by clicking on it (not cgid) AND also `rewrite`

Then click Enable Selected Modules and then Save

FYI - the other existing apache modules (which came with your default install) should be:

`access_compat, alias, auth_basic, authn_core, authn_file, authz_core, authz_host, authz_user, autoindex, deflate, dir, env, filter, mime, mpm_event, negotiation, reqtimeout, setenvif, status`

### Update global Apache directives 
