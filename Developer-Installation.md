_**NOTE: While all of the info below is still relevant, we recommend that you visit [Creating a Development Environment](https://arches.readthedocs.io/en/latest/creating-a-development-environment/) and follow the directions there instead... it's a more thorough explanation of how to interact with Arches in a development setting. Eventually this page will go away.**_

If you are interested in contributing to the Arches project, or would like to be using the latest, non-stable code you should install Arches directly from this repo. Otherwise, for the most recent **stable release** of Arches v4, follow the installation steps in our [User Documentation](https://arches.readthedocs.io/en/stable/installation/#installing-arches).

In addition to the normal [dependencies](https://arches.readthedocs.io/en/latest/requirements-and-dependencies), you will also have to [install `git`](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

### Installing from the Repo

The following steps assume all dependencies are installed correctly, you have an activated virtual environment, and are working within a directory called `Projects` (though the latter is not crucial). Instructions for all of that begin [here](https://arches.readthedocs.io/en/latest/requirements-and-dependencies).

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
(ENV)~/Projects/arches$ pip install -e . --no-binary :all:
(ENV)~/Projects/arches$ pip install -r arches/install/requirements.txt
```

The important part of this command is the `-e` flag, which makes a live link between the contents of this cloned repo and your virtual environment. This allows you to switch branches in the repo and your virtual environment will be automatically use the new branch -- no need to rebuild.

For example, you may wish to switch back to the `stable/4.0.x` branch at this point, in order to begin developing with a stable code-base.

```Shell
(ENV)~/Projects/arches$ git checkout stable/4.0.x
```

#### 3. Create an Arches project and beyond

At this point, you can jump back to the [main documentation](https://arches.readthedocs.io/en/latest/installation) (go to "Next steps...") which will describe how to make a new project and load some sample data into the database. The difference is that you have all of the Arches source code in a local repo clone, so you can make new branches and change whatever you need.