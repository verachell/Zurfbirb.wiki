These instructions are for installing Zurfbirb on your local system. Due to large differences between Linux, Apple and Windows, we will proceed more generally than we did for the remote install (remote instructions have every last step specified exactly). We will also be doing things in a slightly different order than for remote.

## 1. Install ruby, gems and sqlite3
If you have not already done so, ensure that on your system you have these things already installed along with any dependencies that your operating system requires for them: 

- ruby language (preferably the full or dev version of ruby)
- sqlite3 
- these ruby gems: `sanitize`, `sqlite3`, `sequel`, `date`. It's possible you may need to install system dependencies for these - you will need to research this for your operating system. On linux for example, these ruby gems collectively need these Linux packages installed first: build-essential, pkgconf, libsqlite3-dev

To clarify, you need the sqlite3 program for your operating system, as well as the sqlite3 ruby gem - those are 2 separate things.

## 2. Install Apache, update directives, and ensure you can serve a static html page
The official Apache docs give instructions for how to install on various operating systems: https://httpd.apache.org/ Install on your local machine and ensure you can see the default Apache test page when you navigate to `http://localhost` - this should be straightforward.

You may set up your server to use a port other than 80 if you wish, it won't affect Zurfbirb. 

Next, **edit your Apache configuration file** to ensure you have these directives included in your `<Directory>` section. If any line(s) are missing, add it in and save. Then restart Apache.

```
 Options +FollowSymLinks
 Require all granted
 AllowOverride All
```

Then ensure you can serve a home page of your own in static html (e.g. a file called index.html that contains something like `<h1>Hello World</h1>`) 

You may serve this home page from the default Apache web root directory it gives you at install, or you may host it from another directory on your machine, as long as you are now able to see your new page at `http://localhost` (again, a custom port number is OK). 

Now, whatever this directory is that contains your new static html file, will be your **web root** or **document root**. Important: **Make a note of this directory, you will need it later!** 

Once you can view your new file at the home page, you can move on to the next step.

### Troubleshooting
If you are experiencing problems at this point, try these things:
- Make sure your browser is using http (not https). Check your browser settings and ensure that https isn't being forced - if so, temporarily turn off forcing http to https.
- Ensure that the Apache configuration file points to YOUR web root directory
- Ensure that the Apache user (which may not be the same user as you! - on Linux that user is called www-data) has a full path of read and execute permissions all the way in the document root
- Check the Apache error logs (see official Apache docs for error doc location on your operating system)
- restart Apache to ensure any configuration changes you made are applied - check official Apache docs to find out how to do this for your operating system

Assuming you can see your static html file when you point your browser to localhost, you can now move on to setting up CGI programming.

## 3. Configure Apache for CGI
Enable these modules in Apache: `cgi` (not cgid) and `rewrite`. Remember to restart Apache after that.

Now, in your document root (the doc root is the one mentioned in step 2), create a file called `.htaccess`. In that file, put this text:
```
# DISABLE DIRECTORY INDEXES
Options -Indexes +ExecCGI

# Add CGI handlers
AddHandler cgi-script .rb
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

Now still in the same directory, create a file called `rubytest.rb` and put these contents in it. Remember to modify the first line to reflect the correct path for Ruby in your operating system.
```
#!/path/to/rubylang/executable
puts "Content-type: text/html\n\n"
puts "<!doctype html>"
puts "<h1>Ruby</h1>"
puts "<p>Hello world</p>"
```
After saving the file, ensure that `rubytest.rb` has read and execute permissions on it for whoever the Apache user is. In other words, the Apache user needs to both read and execute `rubytest.rb`

Then navigate to `http://localhost/rubytest.rb` and you should see the results in html. 

### Troubleshooting
- If Apache itself gives an error, ensure you have a full path of correct permissions as described in this tutorial including read and execute for `rubytest.rb` AND that the Apache directives for your directory section are as described too.

- If you see the raw code displayed on the page instead, you have a problem with your `.htaccess file` - go back to the previous step, double check all spelling, check that .htaccess is located in the correct directory (the same one that index.html is in) - and restart Apache.

- Check the Apache error logs (see official Apache docs for error log location on your operating system)

- make sure the first line reflects the Ruby language location on your computer. On a Linux operating system, to find this with certainty, in a terminal window type `which ruby`. The output of that (e.g. `/usr/bin/ruby`) needs to go on the first line right after the `#!`, no spaces

- No matter what, restart Apache in case you forgot to do it previously - it doesn't hurt to restart it

Once you can see `http://localhost/rubytest.rb`, move on to the next step.

## 4. Install Zurfbirb
Get the latest release of Zurfbirb at https://github.com/verachell/Zurfbirb/releases. Put the Zurfirb zipped file into your document root (i.e. the same directory as you had rubytest.rb and .htaccess). Rename your .htaccess to OLD_htaccess.

### Now carry out these actions
These actions are things which the install script handles for you on the remote Linux server. But for local use, you need to do these things yourself:

Unzip the zipped file, it will contain a directory. Move its contents (i.e. files and directories) up one level so that you wind up with the new .htaccess file from Zurfbirb in your document root. The Zurfbirb subdirectory should be empty at this point since its contents have been moved up 1 level.

Next ensure all files ending with .rb in the document root and its subdirectories  are readable AND executable by the Apache user. This includes `index.rb` in the document root and the .rb files in the `routed`, `config` and `core` directories.

Remove the `.gitignore` files in the otherwise empty directories `templates` `scripts` `public_auto_urls` `html` `forms` `component_fns` `assets/styles` `assets/images`

### Set up directories for the session file and encryption keys
Anywhere on your machine, but preferably outside of the document root, make a directory - I recommend calling it `zurfbirb_for_apache` but you can call it anything. **Ensure that this new directory is readable, writeable, AND executable by the Apache user** 

_Note: This is slightly different to how it's done on a remote Linux server. On the Linux server install, the script will create 2 separate directories, 1 for the encryption key and 1 for the session file, for security reasons. However, for a local tryout, it won't matter if you have these in 1 directory. If it matters to you, create 2 separate directories instead of 1 - we will show in the next section where these go_

### Set up your configs file appropriately
In the `config` directory, edit the file `config.rb` as follows:

- Uncomment the line saying `DOC_ROOT = "/path/to/webroot"` and change it to specify your web root (as an absolute path, as in the example)

save and close

Now, still in the config directory, edit the file `sess-file-vars.rb` as follows:

At the bottom of the file, add 3 lines describing the following locations but using your values. The relevant directory needs to exist (you made it in the section with the previous subheading), but **the actual files should not exist**:

```
...
$zb_sess_dirname = "/path/to/zurfbirb_for_apache"
$zb_sess_filename = "zb-sess-file.txt"
$zb_sess_crypt_key_file = "/path/to/zurfbirb_for_apache/zb-private.key"
```
If you prefer not to have the private key in the same directory as the session file (which is only the case in local setup anyway, not for the remote server install), then you may change `$zb_sess_dirname` to another directory that you have created, so long as the directory is readable, writeable and executable by the Apache user. Remember a full path of permissions all the way to those directories are necessary for the Apache user.

You can make the filename values for the `.txt` and `.key` files anything you want - I just picked simple examples here. When installing on a remote Linux server, the install script will randomize the file names.

### Done - now check localhost
You are done now, and if you point your browser to `http://localhost` you should be able to see the default Zurfbirb home page. 

If everything is OK and you have the home page, move on to the tutorial for setting up an example site at https://github.com/verachell/Zurfbirb/wiki/Quickstart-tutorial-%E2%80%90-create-a-website-using-Zurfbirb 

#### Troubleshooting

If you don't see the home page or you get an error message, do these things:

- check that you have the new .htaccess file - it should now look different to the one you set up earlier. If it is the same as the old one, something went wrong when you moved the contents of the Zurfbirb directory up one level in the install

- check that the directory you created e.g. `zurfbirb_for_apache` exists where you think it is (NOT the web root) - AND that it the Apache user has r,w,x perms). Ensure the actual directory matches the spelling you gave in `config/sess-file-vars.rb`

- on the browser, navigate to `localhost/404.html` If that goes ok then your basic setup is good but something is going on with your ruby situation. Double check previous steps, including installation of gems.

- be sure all .rb files are executable by the Apache user (index.rb, both files in the config folder, files in the routed folder, all files in core folder) 

- check error log at /var/log/apache2/error.log This will give you clues what is going on.

If none of this puts you on the right track, raise an issue on the repo.

