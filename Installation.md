### Prerequisites

For the installation process you will need a few things installed on your system:

* **pip**: If you don't already have it, you can find instructions to install it here: https://pip.pypa.io/en/latest/installing.html
* **git**: A few options include [GitHub's Desktop Client](https://desktop.github.com) or [Atlassian's SourceTree](https://www.sourcetreeapp.com)
* **PostgreSQL 9.5 with PostGIS**: The easiest way to install this on OS X is [Postgres.app](http://postgresapp.com). For Windows, use the [EnterpriseDB installers linked here](https://www.postgresql.org/download/windows/), and use Stack Builder to get PostGIS.
* **Python 2.7.???***: Arches is built on Python 2.7

###Installing Arches

If you have installed the dependencies, you're ready to install Arches. In the following example, we'll be creating an Arches installation in a new folder called `Projects`.

#### 1. Create the project directory:

    * Create a directory called 'Projects' (or some other meaningful name) on your system. Our entire Arches installation will be placed inside this directory. Once created, open the command prompt and navigate to it.
    
#### 2. Clone the official Arches repo:

        $ git clone https://github.com/archesproject/arches.git
    
    * You will now have a local clone of the working Arches repo. Your directory structure should look like this:
    
            \Projects
                \arches
            
    * [assuming that `pip install arches` will be used for v4, will the app directory be created with this command? will arches only exist in ENV? -AC 12/1/16]

#### 3.  Install virtualenv:

    * Using virtualenv allows us to develop in a sandboxed Python install with specific dependencies that won't interfere with the global Python install. In a command prompt type:

            pip install virtualenv==13.1.2

#### 4. Create a new virtual environment

    * Inside of your `Projects` directory, create your virtual environment with the following command

            $ virtualenv ENV
        
    * You will now have the following directory structure
    
            /Projects
                /ENV

#### 5. Activate the virtual environment

    * On Linux (and other POSIX systems):

            $ source ENV/bin/activate

    * On Windows:

            Projects> ENV\Scripts\activate
            
    * When you've activated this virtual environment, your command prompt (on any operating system) will be prefixed with `(ENV)`. Any python commands you run will now use the Python install that resides in `ENV`.
    
    * To deactivate your virtual environment just type
    
            deactivate
    
        on any operating system. You will see the `(ENV)` prefix disappear, and you'll revert to using the global Python install.
        
#### 6. Set `MODE = 'DEV'`

    * To install Arches for development, the `MODE` must be set. To do this you'll need to create a new file called `settings_local.py`. Place it here, next to the existing `settings.py` file
    
            Projects/
                arches/
                    settings.py         # this file already exists
                    settings_local.py   # add this file
                ENV/
        
        Copy the following text and paste it into your new `settings_local.py` file.
        
            # Override MODE in settings.py for development (gets you extra dependencies)
            # https://github.com/archesproject/arches/wiki/Installation#installing-arches
            MODE = 'DEV'

#### 7. Install Arches:

    * Enter the local repo clone (which contains `setup.py` and `manage.py`)

            (ENV)$ cd arches

        and then use the following three commands:

                (ENV)$ python setup.py install
                (ENV)$ python setup.py develop
                (ENV)$ python manage.py packages -o setup
        
That's it, you're done.  You should now have a folder structure that looks like this:

    Projects/
        arches/     # this is the Arches app directory
        ENV/        # this is the virtual environment directory

###Running Arches

Once Arches is installed, you will need to run the Django development server, ElasticSearch, and (optionally) LiveReload to begin work. Note that by default each of these processes run in the foreground, and thus must be run from separate command prompts. Run all of the following commands from the `/Projects/arches/` directory.

1. Django server (virtual environment must be activated)
    
        (ENV)$ python manage.py runserver
    
    * You will now be able to view your arches app by navigating to `localhost:8000` in a browser.
    
2. ElasticSearch (no need to activate the virtual environment)
    
    * On Linux/OSX
        
            $ source arches/elasticsearch/elasticsearch-2.3.5/bin/elasticsearch
        
        Note: You can add `-d` to run this process in the background
    
    * On Windows
    
            Projects> arches\elasticsearch\elasticsearch-2.3.5\bin\elasticsearch
        
        Note: To run elasticsearch in the background, use [these steps](https://www.elastic.co/guide/en/elasticsearch/reference/2.3/setup-service-win.html).
    
    * ElasticSearch must be running for any database-related operations to work.

3. LiveReload (optional)
    
        (ENV)$ python manage.py packages --operation livereload
    
    * LiveReload will listen for changes made to your app files and will refresh your browser automatically whenever a file is saved. **[This should be filled out more thoroughly--had trouble setting up livereload on windows on first try. -AC]**
    
####Or, use Honcho

Honcho uses `Projects/arches/Procfile` to execute all three commands shown above simultaneously. To install honcho, deactivate your virtual environment (???) and run

    $ pip install honcho
    $ honcho start
   
from `/Projects/arches/`.

Note: Using honcho with Windows may not work properly if you are using a Python version lower than 2.7.11, you may get [this error](https://stackoverflow.com/questions/16405687/python-2-7-on-windows-assert-main-name-not-in-sys-modules-main-name-for-all).

###Troubleshooting

MacOSX

    * When installing you get this error `ValueError: --enable-zlib requested but zlib not found, aborting.`
        
        try running `xcode-select --install` ([for reference](http://stackoverflow.com/questions/32909426/zlib-error-when-installing-pillow-on-mac))
       

## System Architecture

Arches is a Django app that uses Postgres/PostGIS for its database backend. All resource business data is stored as JSON in the Postgres database; PostGIS is now only used for auxiliary functionality.

Each Arches installation includes its own instance of ElasticSearch that resides within the app itself. ElasticSearch is extremely fast and very flexible, allowing adjacent Arches apps to either share clusters or operate completely independent of each other.

In development, the Django webserver can be used to view Arches through a browser. In production, a real webserver (like Apache or nginx) must be used. For more information on configuring Arches for a production environment, please see [[arches-in-production].

[I know all of the distribution architecture hasn't been fully decided, so this can be filled out more and modified at a later date -AC 7/15]

[[[images/system-architecture.png]]](https://raw.githubusercontent.com/wiki/archesproject/arches/images/system-architecture.png)