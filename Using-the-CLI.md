## Arches CLI Commands

Advanced installations of Arches may require some work in a command prompt. Along with default Django commands, a good deal of Arches operations have been built into `manage.py`. In a command prompt you must have your virtual environment [activated](Dev-Installation#4-activate-the-virtual-environment). Then, run the following from your root app directory (the one that contains `manage.py`).

```shell
python manage.py packages -o <operation>
```

The `packages` command is used to performed many different operations. Use `-o` and add any of the following arguments:

+ `setup` installs ElasticSearch, sets up the database, and generates the Procfile that Honcho uses to help with development. Note that setting up the database will _remove all existing data_.
+ `setup_db` will delete and recreate the database, likewise it will _remove all existing data_. This same operation is included in `setup` described above.
+ `setup_elasticsearch` will install (or reinstall) and configure ElasticSearch within your app. This same operation is included in `setup` described above.
+ `import_json [-s <path/to/json/directory]` will import json files that define graphs (generic term for resource models or branches), concepts, or business data. The optional `-s` argument must point to the directory containing the .json files. Without `-s`, the command will look to `settings.RESOURCE_GRAPH_LOCATIONS` for directory paths.
+ `export_json -d '<path/to/json/filename.json>' [-g 'graphid,..'] [-c 'conceptid,..'] [-r 'resourceid,..']` will export graphs (resource models and branches), concepts, or business data to a json file (which could be loaded to another app with `import_json` above. The `-g`, `-c`, and `-r` flags should be followed should be a single string of ids separated by commas, or `'all'`. Note that in a Windows command prompt, `'` should be replaced with `"`. Examples:
    + `export_json -d 'single_graph.json' -g 'ccbd1537-ac5e-11e6-84a5-026d961c88e6'` will export a single graph. You can find the id in the url when viewing the resource model or branch in question in Arches.
    + `export_json -d 'all_resources.json' -r 'all'` will export all of your resources to a single file.
    + `export_json -d 'everything.json' -g 'all' -c 'all' -r 'all'` will export all of your graphs, concepts, and resources. [Cant this be considered a full db dump? as per [here](https://github.com/archesproject/arches/blob/master/arches/app/utils/data_management/resource_graphs/exporter.py#L81), it looks like all of the pieces--cards, forms, etc.--are included... -AC]

## Django CLI Commands

`python manage.py runserver`

Run the Django dev server. Add 0.0.0.0:8000 to explicitly set the host and port (this is necessary on an AWS EC2 instance that is using an ElasticIP, for example).
    
    