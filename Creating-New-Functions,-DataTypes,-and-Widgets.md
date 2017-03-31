A key aspect of Arches is its flexibility. The addition of new Functions, DataTypes, and Widgets to a project can add a wide range of custom behavior. After you have [created a new project](https://github.com/archesproject/arches/wiki/Creating-an-Arches-Project), you can begin adding these new components.

### Functions

In Arches, you have the ability to apply custom functions to any nodes (or series of nodes) in your graph. These functions run when a new tile is saved. For a more thorough explanation of Functions, see [this documentation](https://arches4.readthedocs.io/en/latest/using-the-arches-designer/#function-designer).

Currently, Arches ships with a few default functions, but by studying the existing functions, you can write your own `.py` file and place it in your project's `function` directory. Once you have written a new function, follow the steps below to register it with your app.

#### Registering Functions

First, list the names of functions you already have registered:

    (ENV)$ python manage.py fn list                  

Now you can register your new function with 

    (ENV)$ python manage.py fn register –-source <path to your function's .py file>

For example...
     
    (ENV)$ python manage.py fn register --source /Documents/projects/mynewproject/mynewproject/functions/sample_function.py

Now navigate to the Function Manager in the Arches Designer to confirm that your new function is there and functional. If it's not, you may want to unregister your function, make additional changes, and re-register it. To unregister your function, simply run

    (ENV)$ python manage.py fn unregister --name 'Sample Function'

All commands listed [here](https://github.com/archesproject/arches/wiki/Command-Line-Reference#functions).

### DataTypes

A DataType defines a type of business data. By default, they range from very simple, a string, to complex, a geojson geometry object.

In-depth documentation is still in the works for how to create a new DataType, but in the meantime you can start by studying the sample DataType you'll find in your project's `datatypes` directory.

The process for registering a new DataType is similar to that of registering a new function, just use `datatype` instead of `fn`. Additionally, you can use an `update` command to overwrite an existing DataType (instead of unregistering and re-registering). All commands listed [here](https://github.com/archesproject/arches/wiki/Command-Line-Reference#datatypes).

### Widgets

Each Widget you encounter within the Arches interface is defined with a series of parameters that are stored as JSON.

In-depth documentation is still in the works for how to create a new Widget, but in the meantime you can start by studying the sample widget you'll find in your project's `widgets` directory.

The commands for registering a new Widget are similar to that of registering a new DataType, just use `widget` instead of `datatype`. All commands listed [here](https://github.com/archesproject/arches/wiki/Command-Line-Reference#widgets).