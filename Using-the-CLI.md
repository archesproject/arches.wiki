## Arches CLI Commands

Advanced installations of Arches may require some work in a command prompt. Along with default Django commands, a good deal of Arches operations have been built into `manage.py`. In a command prompt you must have your virtual environment [activated](Dev-Installation#4-activate-the-virtual-environment). Then, run the following from your root app directory (the one that contains `manage.py`).

```shell
python manage.py packages -o <operation>
```

The `packages` command is used to performed many different operations. Use `-o` and add any of the following arguments:

+ `setup` installs ElasticSearch, sets up the database, and generates the Procfile that Honcho uses to help with development. Note that setting up the database will _remove all existing data_.
+ `setup_db` will delete and recreate the database, likewise it will _remove all existing data_. This same operation is included in `setup` described above.
+ `setup_elasticsearch` will install (or reinstall) and configure ElasticSearch within your app. This same operation is included in `setup` described above.
+ `import_graphs [-s <path/to/json/directory or file>]` will import json files that define graphs (generic term for resource models or branches), concepts, or business data. The optional `-s` argument must point to the directory containing the files, or a single file. Without `-s`, the command will look to `settings.RESOURCE_GRAPH_LOCATIONS` for directory paths.
+ `export_json -d '<path/to/json/filename.json>' [-g 'graphid,..'] [-c 'conceptid,..'] [-r 'resourceid,..']` will export graphs (resource models and branches), concepts, or business data to a json file (which could be loaded to another app with `import_json` above. The `-g`, `-c`, and `-r` flags should be followed should be a single string of ids separated by commas, or `'all'`. Note that in a Windows command prompt, `'` should be replaced with `"`. Examples:
    + `export_json -d 'single_graph.json' -g 'ccbd1537-ac5e-11e6-84a5-026d961c88e6'` will export a single graph. You can find the id in the url when viewing the resource model or branch in question in Arches.
    + `export_json -d 'all_resources.json' -r 'all'` will export all of your resources to a single file.
    + `export_json -d 'everything.json' -g 'all' -c 'all' -r 'all'` will export all of your graphs, concepts, and resources. [Cant this be considered a full db dump? as per [here](https://github.com/archesproject/arches/blob/master/arches/app/utils/data_management/resource_graphs/exporter.py#L81), it looks like all of the pieces--cards, forms, etc.--are included... -AC]

## Import/Export Commands

Precede all of the following with `python manage.py packages -o`

`import_reference_data -s 'path_to_rdf_file' -ow 'overwrite' or 'ignore' -st 'stage' or 'keep'`
imports reference data in skos/rdf format

`import_graphs -s 'path_to_graph_or_directory'`
imports resource models or branches in archesjson format.

`import_business_data -s 'path_to_business_data_file' -c 'optional_path_to_mapping_file' -ow 'overwrite' or 'append'`
imports business data

- if no mapping file is indicated command will look for a mapping file named the same as the business data file and in the same directory with extension mapping instead of 'csv' or 'json'. If no mapping file is indicated or found, an error will be thrown and import will stop.
- the ow option determines how resources with duplicate ResourceIDs will be handled
- see this ticket for csv file guidelines https://github.com/archesproject/arches/issues/1460


`export_business_data -d 'path_to_destination_directory' -f 'csv' or 'json' -c 'path_to_mapping_file' -g 'graph_uuids'`
exports business data to csv or json

- for csv export a mapping file is required. The exporter will export all resources of the type indicated in the resource_model_id property of the mapping file. The -g parameter will be ignored.
- for json export no mapping file is required, instead a resource model uuid should be passed into the -g command. The -c parameter will be ignored.

`create_mapping_file -d 'path_to_destination_directory' -g 'comma separated graph uuids'`
exports a mapping file for the indicated graph (this mimics the 'Create Mapping File' command from the graph manager)

`import_mapping_file -s 'path_to_mapping_file'`
imports a mapping file for a particular resource model. This will be used as the export mapping file for a resource by default (e.g. for search export)

`load_concept_scheme -s 'path_to_authority_files'`
loads authority files.
[We should maybe consider deprecating this command.]

## Useful Django CLI Commands

`python manage.py runserver`

Run the Django dev server. Add 0.0.0.0:8000 to explicitly set the host and port (this is necessary on an AWS EC2 instance that is using an ElasticIP, for example).

`python manage.py collectstatic`

Collects all static files and places them in a single directory. Generally only necessary in production. Also allows all static files to be [hosted on another server](https://docs.djangoproject.com/en/1.10/howto/static-files/deployment/#serving-static-files-from-a-cloud-service-or-cdn).

Full `manage.py` commands are documented [here](https://docs.djangoproject.com/en/1.10/ref/django-admin/#available-commands).
    