### Prerequisites

For the installation process you will need a few things installed on your system:

* **pip**: If you don't already have it, you can find instructions to install it here: https://pip.pypa.io/en/latest/installing.html
* **git**: A few options include [GitHub's Desktop Client](https://desktop.github.com) or [Atlassian's SourceTree](https://www.sourcetreeapp.com)
* **PostgreSQL 9.5 with PostGIS**: The easiest way to install this on OS X is [Postgres.app](http://postgresapp.com). To Install for Windows, see the [PostgreSQL Download Page](http://www.postgresql.org/download/)
* **Python 2.7.***: Arches is built on Python 2.7


### Setup the Development Environment

1. Clone Arches repository locally:

    You can get the latest version of the Arches codebase from our [GitHub repository](/archesproject/arches) using git.

2. Install virtualenv:

    virtualenv will allow us to develop in a sandboxed python install with specific dependancies without interfering with the global python install.

    Open a command prompt and type:

        $ pip install virtualenv==13.1.2

3. Install honcho *(optional)*

    Honcho will allow us to easily start up Arches and to test changes faster.

    To install Honcho, type the following in the command prompt:

        $ pip install honcho

4. Create the your Virtual Environment:

    Navigate to the root arches directory and create your virtual environment with the following command:

        $ virtualenv ENV

5. Activate your Virtual Environment

    On Linux, OS X (and other POSIX systems):

        $ source ENV/bin/activate

    On Windows:

        > \path to 'Projects'\ENV\Scripts\activate

6. Install Arches for development:

    Create a new file called arches\settings_local.py and paste in the following text:

        # Override settings.py to installing with Dev mode to get you extra dependencies. 
        # https://github.com/archesproject/arches/wiki/Setting-up-your-development-environment/ 
        MODE = 'DEV'


    This file tells Django to install Arches as a developer.

    To install Arches, type the following in the command prompt:

        $ python setup.py install
        $ python setup.py develop

        $ python manage.py packages -o setup

### Start Development

You can use Honcho to assist starting Arches, ElasticSearch and LiveReload:

        $ honcho start

### Install Notes

#### Mac OSX

Potential issues:
* When installing you get this error `ValueError: --enable-zlib requested but zlib not found, aborting.`
  * try running `xcode-select --install` from http://stackoverflow.com/questions/32909426/zlib-error-when-installing-pillow-on-mac