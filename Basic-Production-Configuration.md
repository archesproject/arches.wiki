## Overview

_**NOTE: June 7, 2018 - This page is no longer maintained, and will be removed in the future. Please visit [Serving Arches with Apache](https://arches.readthedocs.io/en/stable/serving-arches-with-apache/) in the official documentation.**_

When you are finished with development on your Arches app, it's time to put it into production. Configurations will differ greatly from project to project, but a few tasks must be handled no matter what:

+ [Switch to a production webserver](#serving-arches-with-apache)
+ [Pass static file handling over the new webserver](#handling-static-files)
+ [Set `DEBUG = False`](#setting-debug--false)

Below are steps for accomplishing these tasks. Please see the "Dev/Production Strategies" section to read about some more complex and efficient strategies.

## Serving Arches with Apache

During development, it's easiest to use the Django webserver to view progress on your app. However, once you are ready to put the app into production, you'll have to use a more efficient webserver like Apache or nginx.

We have the most experience using Apache, which is very easy to install and configure. The following instructions work for Ubuntu 14.04, minor changes may be necessary for a different OS.

1. Get apache2 and the wsgi mod

    ```
    $ sudo apt-get install apache2
    $ sudo apt-get install libapache2-mod-wsgi
    ```

2. In order to properly configure Apache, we must:

    + Create a python daemon process: make python-path to app and to the python virtual environment
    + Set the path to your app's wsgi.py file and reference to the python daemon process created above
    + Give Apache access to the main app directory

    All of these tasks are handled by adding a block of code to Apache's `../sites-enabled/000-default.conf` file. Use this command to open the file

    ```
    $ sudo nano /etc/apache2/sites-enabled/000-default.conf
    ```

    and under `<VirtualHost *:80>` paste the following code, changing directory and file paths where necessary:

    ```
    WSGIDaemonProcess arches python-path=/home/ubuntu/Projects/arches/arches:/home/ubuntu/Projects/ENV/lib/python2.7/site-packages
    WSGIScriptAlias / /home/ubuntu/Projects/arches/arches/wsgi.py process-group=arches

    <Directory /home/ubuntu/Projects/arches>
            Options Indexes FollowSymLinks
            AllowOverride None
            Require all granted
    </Directory>
    ```

    Use `ctrl+x` to save the file.

3. Now we must give the Apache write-permission in a few locations. Do that by first changing the permissions of the necessary files and directories, and second by setting the Apache user as the group. Note that the Apache user on Ubuntu is `www-data` (used in the example below), and on CentOS it is `httpd`.

    ```
    $ sudo chmod 664 /home/ubuntu/Projects/arches/arches/arches.log
    $ sudo chgrp www-data /home/ubuntu/Projects/arches/arches/arches.log
    $ sudo chmod 775 /home/ubuntu/Projects/arches/arches
    $ sudo chgrp www-data /home/ubuntu/Projects/arches/arches
    ```

    These commands should give Apache sufficient permissions to create and modify the arches/uploadedfiles directory (where user uploads are stored by default) and the arches/tileserver directory where Tilestache caches tiles that it renders.

    _Please post to the [Arches forum](https://groups.google.com/forum) if you find that more permissions need to be modified, or these directions can be simplified further._

4. Finally, restart Apache.

    **Ubuntu**
    ```
    $ sudo service apache2 restart
    ```

    **CentOS**
    ```
    $ sudo /sbin/service httpd restart
    ```

You should now be able to view your app from any web browser by navigating directly to your IP address (you don't need to run the Django dev server now).

Note that with Apache serving your app, any changes to a .py file will not be reflected in the app until you restart Apache (use the command shown above). If you want to avoid this manual restart/reload step, [this](http://blog.dscpl.com.au/2008/12/using-modwsgi-when-developing-django.html) and [this](https://modwsgi.readthedocs.io/en/develop/user-guides/reloading-source-code.html) will get you started.

If you are still in development and just want to use Apache instead of the Django server (and keep getting the lengthy Django error messages instead of a 500 page), you can rejoice and stop here. Otherwise, continue on...

## Handling Static Files

There are two cases in which you need to follow these directions to handle static files (js, css and images): 1. You are going to set DEBUG = False, at which point Django will no longer serve them, or 2. You are leaving `DEBUG = True` but are developing and serving your app from a non-root location, say www.example.com/arches4 instead of www.example.com.

1. Create a new directory to hold the static files. Place this within your app, adjacent to the `models` and `templates` directories.

    ```
    $ sudo mkdir /home/ubuntu/Projects/arches/arches/static
    ```

2. Now open your `settings.py` (or `settings_local.py` file, and add these lines to it:

    ```
    STATIC_ROOT = os.path.join(PACKAGE_ROOT, 'static')
    STATIC_URL = "/static/"
    ```

    This will point Django to your new static directory, and also tell it how to create a URL that points to that directory. 

3. From within the directory that holds your `manage.py` file, run this command:

    ```
    $ python manage.py collectstatic
    ```

    Watch as all of your static files (including those that come standard with Django) are copied to the new directory. Now we are ready to tell Apache where to find them. 

4. Use

    ```
    $ sudo nano /etc/apache2/sites-enabled/000-default.conf
    ```

    to open the same configuration file as you modified above. You'll see `<VirtualHost *:80>` at the top and some familiar code below it. Below the original code you added, paste this block, changing paths as necessary.

    ```
    Alias /static/ /home/ubuntu/Projects/arches/arches/static/

    <Directory /home/ubuntu/Projects/arches/arches/static>
            Options Indexes FollowSymLinks
            AllowOverride None
            Require all granted
    </Directory>
    ```

    The Alias line tells Apache where to look when Django sends it the `/static/` URL, and the subsequent block allows Apache access to your newly created static directory.

4. Finally, restart Apache.

    ```
    $ sudo service apache2 restart
    ```
 
Note that you must now run the `collectstatic` command _any time_ you make any changes to .js or .css files.

## Setting DEBUG = False

Now that you have turned over the webserver responsibilities to a production webserver (in this case, Apache), you are ready for the final step. Open your `settings.py` (or `settings_local.py`) file, and set `DEBUG = False` (just add that line if necessary). Now restart Apache.

Turning off the Django debug mode will:

1. Suppress the verbose Django error messages in favor of a standard 404 or 500 error page.
    Make sure these files exist in your templates directory!
2. Cause Django to stop serving static files.
    This is fine, because we have Apache doing that now.

You will now find Django error messages printed in your `arches.log` file.
