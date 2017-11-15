If you are interested in contributing to the Arches project, or would like to be using the latest, non-stable code you should install Arches directly from this repo. Otherwise, for the most recent **stable release** of Arches v4, follow the installation steps in our [User Documentation](https://arches4.readthedocs.io/en/latest/installation/#installing-arches).

In addition to the normal [dependencies](https://arches4.readthedocs.io/en/latest/requirements-and-dependencies), you will also have to [install `git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

+ [Installing](#installation)
+ [Troubleshooting](#troubleshooting)
+ [Loading Sample Data](#loading-sample-data)
+ [v3 System Architecture](#system-architecture) (this may go away or be relocated... 3-19-17 -AC)

### Installing from the Repo

The following steps assume all dependencies are installed correctly, you have an activated virtual environment, and are working within a directory called `Projects` (though the latter is not crucial). Instructions for all of that begin [here](https://arches4.readthedocs.io/en/latest/requirements-and-dependencies).

#### 1. Clone the official Arches repo, or, if you plan to contribute code, clone your own fork of this repo.

```Shell
~$ cd Projects
~/Projects$ git clone https://github.com/archesproject/arches.git
```

#### 2. Enter the repo and install Arches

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

The important part of this command is the `-e` flag, which makes a live link between the contents of this cloned repo and your virtual environment. This allows you to switch branches in the repo and your virtual environment will be automatically using that code, without the need to rebuild. For example, you may wish to switch back to the `stable/4.0.x` branch at this point, in order to begin developing with a stable code-base.

```Shell
(ENV)~/Projects/arches$ git checkout stable/4.0.x
```

#### 3. Create an Arches project and beyond

At this point, you can jump back to the [main documentation](https://arches4.readthedocs.io/en/latest/requirements-and-dependencies) (go to "Create a new Project") which will describe how to make a new project and load some sample data into the database. The difference is that you have all of the Arches source code in a local repo clone, so you can make new branches and change whatever you need.

## System Architecture

Arches is a Django app that uses Postgres/PostGIS for its database backend. All resource business data is stored as JSON in the Postgres database.

In development, the Django webserver can be used to view Arches through a browser. In production, a real webserver like Apache or nginx must be used. For more information on configuring Arches for a production environment, please see [[Basic Production Configuration]].

[I know all of the distribution architecture hasn't been fully decided, so this can be filled out more and modified at a later date -AC 7/16]

[[[images/system-architecture.png]]](https://raw.githubusercontent.com/wiki/archesproject/arches/images/system-architecture.png)