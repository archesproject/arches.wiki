**NOTE: June 8, 2018 - This page is no longer maintained, and will be removed in the future. Please see [Installing Dependencies on Windows](http://arches.readthedocs.io/en/stable/requirements-and-dependencies/#installing-dependencies-on-windows) in the official documentation.**

While installing dependencies, be aware that you must install 32-bit or 64-bit versions of all dependencies based on your Windows system's architecture. In our experience, the following installation order should work well.

#### PostgreSQL 9.6 with PostGIS 2.3
Use the [EnterpriseDB installers](https://www.postgresql.org/download/windows/), and use Stack Builder (included) to get PostGIS.
After installation, add the following to your system's PATH environment variable: C:\Program Files\PostgreSQL\9.6\bin
#### GDAL and GEOS
Use the OSgeo4W installer found [here](https://trac.osgeo.org/osgeo4w/) and choose to install the GDAL package (you don't need to install QGIS or GRASS).
After installation, add the following to your system's PATH environment variable: C:\OSGeo4W64\bin
#### git
You can install git for Windows here: https://git-scm.com/download/win (this link starts the download!).
#### Bower
Requires NodeJS/npm. Installation instructions here: https://bower.io/#install-bower
#### Mapnik
_If you are on 64-bit Windows you will not be able to install Mapnik; the Python bindings are not compatible._
Arches is fully functional without Mapnik, but some of the extra map overlay capabilities are lost. Specifically, if you are adding a Tilestache layer as a map overlay, you will not be able to use any of the Mapnik-based providers as described in this section of the [Tilestache documentation](http://tilestache.org/doc/#providers).
#### JDK
Use the installers found here: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html.
Once installed, find Java on your operating system. It will be somewhere like `C:\Program Files\Java\jdk*.*.*_**`. Now take that full path, and add it to the JAVA_HOME system environment variable.
#### Python 2.7.x
We recommend using 2.7.13, found here: https://www.python.org/downloads/ You must choose 32-bit or 64-bit Python depending on your operating system architecture.
#### pip
If you are using Python < 2.7.9, you will need to get pip from here: https://pip.pypa.io/en/latest/installing.html. Later versions of Python should include pip on installation. To be safe, you may as well upgrade pip right away.

    python -m pip install --upgrade pip

#### Shapely
On Windows, the Shapely python library **doesn't install correctly by default**. We recommend that _after_ creating and activating your virtual environment but _before_ installing Arches, you download the appropriate file for your system architecture (32-bit or 64-bit), Shapely‑1.5.17‑cp27‑cp27m‑<win32 or win-amd64>.whl, from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely) and then run

    pip install path/to/Shapely....whl
#### Elasticsearch
Take care of this after you have Arches fully installed. Use the command recommended in [[Installing and Running Elasticsearch]].