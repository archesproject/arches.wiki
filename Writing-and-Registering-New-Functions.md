In Arches, you have the ability to apply custom functions to any nodes (or series of nodes) in your graph. These functions run when a new tile is saved. For a more thorough explanation of Functions, see [this documentation](https://arches4.readthedocs.io/en/latest/using-the-arches-designer/#function-designer).

Currently, Arches ships with a few default functions, but with some Python experience you can write and register your own.

---

delete your build dir 'arches/build' and then install arches and create a new project
    
    (env)$ python setup.py install
    (env)$ cd [to where you want to create your project]
    (env)$ arches-project create mynewproject
    (env)$ cd mynewproject

install and run elasticsearch

    (env)$ python manage.py es install
    (env)$ ./elasticsearch-5.2.1/bin/elasticsearch -d

set up your database, import graphs and start your django server

    (env)$ python manage.py packages -o setup_db
    (env)$ python manage.py packages -o import_graphs
    (env)$ python manage.py runserver

to add a function ...
list the names of functions you have registered:

    (env)$ python manage.py fn list                  

register a new function (-s [the path to your function's py file]):

     (env)$ python manage.py fn register --source Documents/projects/mynewproject/mynewproject/functions/sample_function.py

navigate to your graph's function manager to confim that your new function is there and working. If it's not, you may want to unregister your function and make additional changes.
to unregister your function, simply run:

    (env)$ python manage.py fn unregister --name 'Sample Function'