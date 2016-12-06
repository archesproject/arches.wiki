## CLI Commands

Setting up and running Arches may require some work in a command prompt. Along with default Django commands, a good deal of Arches operations have been built into `manage.py`. In a command prompt you must have your virtual environment [activated](Dev-Installation#4-activate-the-virtual-environment). Then, run the following from your root app directory (the one that contains `manage.py`).

* `python manage.py runserver`

    * run the Django dev server. Add 0.0.0.0:8000 to explicitly set the host and port (this is necessary on an AWS EC2 instance, for example).
    
    