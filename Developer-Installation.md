_To install the most recent **stable release** of Arches v4, see our [User Documentation](https://arches4.readthedocs.io/en/latest/installation/#installing-arches)._

+ [System Requirements](#system-requirements)
+ [Dependencies](#dependencies)
+ [Installing](#installation)
+ [Troubleshooting](#troubleshooting)
+ [Loading Sample Data](#loading-sample-data)
+ [v3 System Architecture](#system-architecture) (this may go away or be relocated... 3-19-17 -AC)

### System Requirements

Arches works on Linux, Windows, or macOS, but some of its dependencies may be more difficult to install on certain operating systems. Most enterprise-level installations of Arches have been created on Linux servers.

To begin development or make a test installation of Arches, you will need the following:

+ 2gb disk space
    + 1.5gb for all dependencies and 600mb for Arches.
    + In production, the amount of disk space you need will depend on the number of resources in your database, specifically uploaded images or media files.

+ 4gb memory (RAM)
    + This recommendation is calculated by the fact that ElasticSearch requires 2gb to run, and as per ElasticSearch documentation no more than half of your system’s memory should be dedicated to ElasticSearch. Please read [[Installing and Running ElasticSearch]] to learn more.
---

Please note that Arches v4 beta release is only fully supported in Chrome.

### Dependencies

For the installation process you will need the following installed on your system:

* **PostgreSQL 9.6 with PostGIS 2.3**: The easiest way to install this on OS X is [Postgres.app](http://postgresapp.com). For Windows, use the [EnterpriseDB installers](https://www.postgresql.org/download/windows/), and use Stack Builder (included) to get PostGIS.
* **GDAL** and **GEOS**: GDAL Version > 1.11.5. On Windows, use the OSgeo4W installer, and choose to install the GDAL package. GEOS version 3.6.1 (3.6.2 has caused trouble on macOS).
* **Python 2.7.x**: Installation instructions here: https://www.python.org/downloads/. We recommend 2.7.12, and on Windows you must choose 32-bit or 64-bit Python depending on your operating system architecture.
  * **pip**: If you are using Python < 2.7.9, you will need to get pip from here: https://pip.pypa.io/en/latest/installing.html. In Python 2.7.9 and later, pip is included by default. For good measure, you may as well upgrade pip right away with this command `python -m pip install --upgrade pip`.
* **git**: A few options include [GitHub's Desktop Client](https://desktop.github.com) or [Atlassian's SourceTree](https://www.sourcetreeapp.com).
* **Bower**: Requires NodeJS/npm. Installation instructions here: https://bower.io/#install-bower 
* **Mapnik**: Version 2.2 - Installation instructions here: http://mapnik.org/pages/downloads.html. _If you are on 64-bit Windows you will not be able to install Mapnik; the Python bindings are not compatible. Please read [this note](https://github.com/archesproject/arches/wiki/Installing-Dependencies-on-Windows#mapnik) about how this limitation affects Arches._
* **JDK**: Use the installers found here: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html. On Windows, be sure to set the JAVA_HOME system environment variable.
* **Elasticsearch 5.2.1**: Technically speaking, Elasticsearch is a dependency. However, Arches comes with an easy way to install it, which is described in [[Installing and Running Elasticsearch]]. We recommend waiting until step 7 to deal with Elasticsearch.

[[Installing Dependencies on Windows]]

[[Installing Dependencies on macOS]]

[Full install script on macOS](https://gist.github.com/jmunowitch/35eb1d20a0b9cbf86f4b0eb4b167d43a)

[[Installing Dependencies on Ubuntu]]

### Installation

After installing the dependencies, you're ready to begin. If you hit errors during the process, checkout the [Troubleshooting](#troubleshooting) section below. In the following example, we'll be creating a development Arches installation in a new folder called `Projects`. Create this directory and enter it before beginning.
    
#### 1. Clone the official Arches repo into `Projects`, or, if you plan to contribute code, clone your own fork of this repo.

```Shell
~$ cd Projects
~/Projects$ git clone https://github.com/archesproject/arches.git
```

You will now have a local clone of the working Arches repo. Your directory structure should look like this:

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/<br>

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
        
When you've activated this virtual environment, your command prompt (on any operating system) will be prefixed with `(ENV)`. Any Python commands you run will now use the Python installation that resides in `ENV`.

To deactivate the virtual environment (which you shouldn't do now) type `deactivate` from any directory. You will see the `(ENV)` prefix disappear, and you'll revert to using the global Python installation.
        
##### 5. (OPTIONAL) Create `settings_local.py`

_If you are not using Windows, you can skip this step and move to #6. However, we recommend getting used to using a `settings_local.py` file, as it is a necessary step when moving your app into production._

Creating a `settings_local.py` file is the best way alter your app's settings in an environment-specific way. For example, if you have installed the app on two different servers, the postgres credentials will need to be defined differently on each one. It is especially useful if you are developing in a Windows environment, because certain variables are only necessary on Windows.

To get started, download [this gist](https://gist.github.com/mradamcox/13eb4f5b4455e59340c8cefe48625505) into `~/Projects/arches/arches/`, next to the existing `settings.py` file. To do so from the command line, enter the appropriate directory and use `curl`.

```Shell
(ENV)~/Projects$ cd arches/arches
(ENV)~/Projects/arches/arches$ curl https://gist.githubusercontent.com/mradamcox/13eb4f5b4455e59340c8cefe48625505/raw -o settings_local.py
```

Note that any variables in `settings.py` can be overridden in `settings_local.py`. It's most useful to do this to store passwords and environment-specific settings. The two described below will need to be set on any Windows installation.

`GDAL_LIBRARY_PATH = 'C:/OSGeo4W64/bin/gdal201.dll'`

This setting must point to the GDAL .dll that comes with the OSGeo4w installation. An example path is included in the gist linked above.

`TILE_CACHE_CONFIG`

Refer to the example in the gist linked above. Uncomment and adjust the path as necessary. It must begin with `file:///`.

---

At this point, your directory structure should look like

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;arches/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings.py _#existing file_<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings_local.py _#newly downloaded_<br>
> &#9492;&#9472;&nbsp;ENV/<br>

#### 6. Install Arches

Enter the local repo clone (which contains `setup.py` and `manage.py`)

```Shell
(ENV)~/Projects$ cd arches
```

and then use the following commands:

```Shell
(ENV)~/Projects/arches$ bower install
(ENV)~/Projects/arches$ pip install -e . --no-binary :all:
(ENV)~/Projects/arches$ pip install -r arches/install/requirements.txt
```

Arches is now installed in the virtual environment, and your directory structure should look like this:

> Projects/<br>
> &#9492;&#9472;&nbsp;arches/ _#this is the Arches app directory_<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings_local.py _#you added this file_<br>
> &#9492;&#9472;&nbsp;ENV/ _#your virtual environment lives here_<br>

#### 7. Create the Database

At this point, you should [install Elasticsearch and **make sure it is running**](https://github.com/archesproject/arches/wiki/Installing-and-Running-Elasticsearch).

Once Elasticsearch is running, you can setup your database with the following command:

```Shell
(ENV)~/Projects/arches$ python manage.py packages -o setup_db
```

#### 8. Run Arches

Now you are ready to run the Django development web server and view Arches.
    
```Shell
(ENV)~/Projects/arches$ python manage.py runserver
```

You will now be able to view your Arches installation by navigating to `localhost:8000` in a browser. The default login credentials are 'admin' for both username and password. To change this password and create new users, navigate to `localhost:8000/admin`.

### Troubleshooting

##### macOS

* If you get this error `ValueError: --enable-zlib requested but zlib not found, aborting.`
    
    try running `xcode-select --install` ([for reference](http://stackoverflow.com/questions/32909426/zlib-error-when-installing-pillow-on-mac))

##### Windows

* You may have trouble installing the `shapely` Python library. We have solved this by downloading the shapely installer found [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely) (use the appropriate ..27...whl file). Once downloaded, you can use `pip` in your virtual environment like this:

        (ENV)C:\Projects\arches> pip install path\to\installer.whl

    Further note: you may need to upgrade pip for this install to work.
    
        python -m pip install --upgrade pip

### Loading Sample Data

Now that your database has been setup, you can load some of the sample concepts, resource models, branches, and map overlays that come with Arches. Again, make sure your virtual environment is activated and you have Elasticsearch running, then run the following in sequence of commands. For more info read [[Command Line Reference]].

```Shell
python manage.py packages -o import_reference_data -s arches/db/schemes/arches_concept_scheme.rdf -ow overwrite -st keep
python manage.py packages -o import_reference_data -s arches/db/schemes/arches_concept_collections.rdf -ow overwrite -st keep
python manage.py packages -o import_graphs
python manage.py packages -o import_business_data -s tests/fixtures/data/csv/heritage_resource_model.csv -ow overwrite
python manage.py packages -o add_tileserver_layer -m arches/tileserver/world.xml -n world_basemap -b
python manage.py packages -o add_tileserver_layer -m arches/tileserver/hillshade.xml -n hillshade
```

These commands will

+ import pre-made concept schemes
+ import pre-made dropdown menus
+ import pre-made resource models and graphs (described [here](https://arches4.readthedocs.io/en/latest/arches-hip-contents/))
+ add a sample map overlay of a hillshade near San Francisco, CA, USA
+ add a sample basemap made from a simple world shapefile
    
## System Architecture

Arches is a Django app that uses Postgres/PostGIS for its database backend. All resource business data is stored as JSON in the Postgres database.

In development, the Django webserver can be used to view Arches through a browser. In production, a real webserver (like Apache or nginx) must be used. For more information on configuring Arches for a production environment, please see [[Basic Production Configuration]].

[I know all of the distribution architecture hasn't been fully decided, so this can be filled out more and modified at a later date -AC 7/16]

[[[images/system-architecture.png]]](https://raw.githubusercontent.com/wiki/archesproject/arches/images/system-architecture.png)