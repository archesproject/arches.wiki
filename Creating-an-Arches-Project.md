_**NOTE: June 7, 2018 - This page is no longer maintained, and will be removed in the future. You can find the command for creating a new project in [Installation](https://arches.readthedocs.io/en/stable/installation/) in the official documentation.**_

Arches "projects" facilitate all of the customizations that you will need to make one installation of Arches different from the next. You can update html to modify web page branding, and add functions, datatypes, and widgets to introduce new functionality. A project sits outside of your virtual environment, and contains the `manage.py` file that you will use to run commands on your database, as well as your `settings.py` and `settings_local.py` files.

> **Note 1** If you intend to contribute to the Arches code-base, you will likely not deal with projects at all. You will be working directly with a cloned fork of the repo, and then rebuilding it into your virtual environment. Projects are used to create applications that stand apart from the Arches code.

> **Note 2** If you want more than one project on the same server, you'll need to make some changes to some of these files, and also set up separate ElasticSearch instances. _More on that coming soon..._

To create a project, you must have [Arches installed](Developer-Installation) and your virtual environment activated. Then navigate to the directory where you would like to place your project, and use the following command

**Linux and macOS**

    arches-project create my_project

**Windows**

    python C:\Projects\ENV\Scripts\arches-project create my_project

_On Windows, you need to explicitly call Python, and provide the full path to the `arches-project` file that is in your virtual environment._

The result will be a new directory structured like this (not all files shown!):

> my_project/<br>
> &#9492;&#9472;&nbsp;manage.py<br>
> &#9492;&#9472;&nbsp;my_project/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;settings.py<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;datatypes/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;functions/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;media/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;templates/<br>
> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#9492;&#9472;&nbsp;widgets/<br>

Once your project has been created, enter `my_project` and run all your commands from `manage.py`

To begin customizing your app, check out the contents of the `templates` directory, and begin working with the contents of those files.