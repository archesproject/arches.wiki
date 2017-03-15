### Prerequisites

For the installation process you will need a few things installed on your system:

* **PostgreSQL 9.6 with PostGIS 2.3**: The easiest way to install this on OS X is [Postgres.app](http://postgresapp.com). For Windows, use the [EnterpriseDB installers](https://www.postgresql.org/download/windows/), and use Stack Builder (included) to get PostGIS.
* **GDAL** and **GEOS**: Version > 1.11.5. On Windows, use the OSgeo4W installer, and choose to install the GDAL package.
* **Python 2.7.x**: Installation instructions here: https://www.python.org/downloads/
* **pip**: If you don't already have it, you can find installation instructions here: https://pip.pypa.io/en/latest/installing.html. You may as well upgrade pip right away. Once installed, run `python -m pip install --upgrade pip`.
* **git**: A few options include [GitHub's Desktop Client](https://desktop.github.com) or [Atlassian's SourceTree](https://www.sourcetreeapp.com).
* **Bower**: Requires NodeJS/npm. Installation instructions here: https://bower.io/#install-bower 
* **Mapnik**: Installation instructions here: http://mapnik.org/pages/downloads.html
* **JDK**:
* **Elasticsearch**: Please read [[Installing Elasticsearch]] regarding Arches and Elasticsearch.

### Installing Arches

After installing the dependencies, you're ready to begin. In the following example, we'll be creating a development Arches installation in a new folder called `Projects`. Create this directory and enter it before beginning. If you hit errors, checkout the [Troubleshooting](#troubleshooting) section below.
    
#### 1. Clone the official Arches repo into `Projects`

```Shell
~$ cd Projects
~/Projects$ git clone https://github.com/archesproject/arches.git
```

You will now have a local clone of the working Arches repo. Your directory structure should look like this:

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/<br>

*[assuming that `pip install arches` will be used for v4, will the app directory be created with this command? will arches only exist in ENV? -AC 12/1/16]*

#### 2.  Install virtualenv

Using virtualenv allows us to develop in a sandboxed Python install with specific libraries that won't interfere with the global Python install. Use pip to install this package.

```Shell
~/Projects$ pip install virtualenv==15.1.0
```

#### 3. Create a new virtual environment in `Projects`

Inside of your `Projects` directory, create your virtual environment with the following command

```Shell
~/Projects$ virtualenv ENV
```
    
You should now have the following directory structure

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/<br>
> &#9492;&#9472;&nbsp;ENV/<br>

#### 4. Activate the virtual environment

##### Linux and macOS

```Shell
~/Projects$ source ENV/bin/activate
```

##### Windows

```Shell
C:\Projects> ENV\Scripts\activate
```
        
When you've activated this virtual environment, your command prompt (on any operating system) will be prefixed with `(ENV)`. Any Python commands you run will now use the Python install that resides in `ENV`.

To deactivate the virtual environment (which you shouldn't do now) type `deactivate` from any directory. You will see the `(ENV)` prefix disappear, and you'll revert to using the global Python install.
        
#### 5. Create `settings_local.py`

You will need to alter `settings.py` to change some app settings, but creating a `settings_local.py` file will be your preferred way to alter your app's settings in an environment-specific way. Consider this necessary if you ever plan to move the app to production.

Download [this gist](https://gist.github.com/mradamcox/13eb4f5b4455e59340c8cefe48625505) into `~/Projects/arches/arches/`, next to the existing `settings.py` file. To do so from the command line, enter the appropriate directory and use `curl`.

```Shell
(ENV)~/Projects$ cd arches/arches
(ENV)~/Projects/arches/arches$ curl https://gist.githubusercontent.com/mradamcox/13eb4f5b4455e59340c8cefe48625505/raw -o settings_local.py
```

The resulting directory structure should look like

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;arches/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings.py _#existing file_<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings_local.py _#newly downloaded_<br>
> &#9492;&#9472;&nbsp;ENV/<br>
    
[I created [issue #1290](https://github.com/archesproject/arches/issues/1290) to streamline this step -AC 12/1/16]

##### Contents of `settings_local.py`

Note that any variables in `settings.py` can be overridden in `settings_local.py`. Below are some of the most commonly needed.

`MODE` Use 'PROD' or 'DEV' for production and development, respectively. For this installation, leave 'DEV'.

`MAPBOX_API_KEY` Arches uses MapBox, so you will need an API key to enable the mapping capabilities. Acquiring a key is very easy, just create a free account at [MapBox](https://www.mapbox.com). On your [studio home page](https://www.mapbox.com/studio/), you'll see a default Access Token (it begins with `pk.`). Paste this key to `settings_local.py`. You don't need to do this now, just sometime before you start using the Arches interface.

`GDAL_LIBRARY_PATH` This setting is only needed in a Windows environment, and must point to the GDAL .dll that comes with the OSGeo4w installation. An example path is included.

#### 6. Install Arches

Enter the local repo clone (which contains `setup.py` and `manage.py`)

```Shell
(ENV)~/Projects$ cd arches
```

and then use the following commands:

```Shell
(ENV)~/Projects/arches$ bower install
(ENV)~/Projects/arches$ python setup.py install
(ENV)~/Projects/arches$ python setup.py develop
(ENV)~/Projects/arches$ python manage.py packages -o setup
```
        
Note that the final command `setup` will install a local instance of ElasticSearch into your app. If you'd like to use an existing instance, just make sure the ElasticSearch service is running and use `setup_db` instead of `setup`.

That's it, you're done. Your final directory structure should looks like this:

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/ _#this is the Arches app directory_<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings_local.py _#you added this file_<br>
> &#9492;&#9472;&nbsp;ENV/ _#your virtual environment lives here_<br>
    
###Troubleshooting

* When installing on MacOSX you get this error `ValueError: --enable-zlib requested but zlib not found, aborting.`
    
    try running `xcode-select --install` ([for reference](http://stackoverflow.com/questions/32909426/zlib-error-when-installing-pillow-on-mac))

* On Windows, you may have trouble installing the `shapely` Python library. We have solved this by downloading the shapely installer found [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely) (use the appropriate ..27...whl file). Once downloaded, you can use `pip` in your virtual environment like this:

        (ENV)C:\Projects\arches> pip install path\to\installer.whl

    Further note: you may need to upgrade pip for this install to work.
    
        python -m pip install --upgrade pip

###Running Arches

Once Arches is installed, you will need to run the Django development server, ElasticSearch, and (optionally) LiveReload to begin work. Note that by default each of these processes run in the foreground, and thus must be run from separate command prompts. Run all of the following commands from the `/Projects/arches/` directory.

#### 1. Django server (virtual environment must be activated)
    
```Shell
(ENV)~/Projects/arches$ python manage.py runserver
```

You will now be able to view your arches app by navigating to `localhost:8000` in a browser.
    
#### 2. ElasticSearch (no need to activate the virtual environment)
    
On Linux/OSX

```Shell
~/Projects/arches$ source arches/elasticsearch/elasticsearch-2.3.5/bin/elasticsearch
```

* Note: You can add `-d` to run this process in the background

On Windows

```Shell
C:\Projects> arches\elasticsearch\elasticsearch-2.3.5\bin\elasticsearch
```
    
* Note: To run this process in the background, check out [these steps](https://www.elastic.co/guide/en/elasticsearch/reference/2.3/setup-service-win.html).

ElasticSearch must be running for any database-related operations to work.

#### 3. LiveReload (optional)

```Shell
(ENV)/Projects/arches$ python manage.py packages --operation livereload
```

* LiveReload will listen for changes made to your app files and will refresh your browser automatically whenever a file is saved. **[This should be filled out more thoroughly--had trouble setting up livereload on Windows on first try. -AC]**
    
####Or, use Honcho

Honcho uses `Projects/arches/Procfile` to execute all three commands shown above simultaneously. To install honcho, deactivate your virtual environment (???) and run

```Shell
/Projects/arches$ pip install honcho
/Projects/arches$ honcho start
```

Note: Using honcho with Windows may not work properly if you are using a Python version lower than 2.7.11, you may get [this error](https://stackoverflow.com/questions/16405687/python-2-7-on-windows-assert-main-name-not-in-sys-modules-main-name-for-all).

## System Architecture

Arches is a Django app that uses Postgres/PostGIS for its database backend. All resource business data is stored as JSON in the Postgres database; PostGIS is now only used for auxiliary functionality.

Each Arches installation includes its own instance of ElasticSearch that resides within the app itself. ElasticSearch is extremely fast and very flexible, allowing adjacent Arches apps to either share clusters or operate completely independent of each other.

In development, the Django webserver can be used to view Arches through a browser. In production, a real webserver (like Apache or nginx) must be used. For more information on configuring Arches for a production environment, please see [[arches-in-production]].

[I know all of the distribution architecture hasn't been fully decided, so this can be filled out more and modified at a later date -AC 7/16]

[[[images/system-architecture.png]]](https://raw.githubusercontent.com/wiki/archesproject/arches/images/system-architecture.png)