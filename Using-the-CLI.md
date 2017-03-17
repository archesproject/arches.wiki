## Arches CLI Commands

Advanced installations of Arches may require some work in a command prompt. Along with default Django commands, a good deal of Arches operations have been built into `manage.py`. In a command prompt you must have your virtual environment [activated](Dev-Installation#4-activate-the-virtual-environment). Then, run the following commands from your root app directory (the one that contains `manage.py`).

### Installation-Related Commands

Read [[Dev-Installation]] for the full development installation procedure. Only use the installation commands below if you know what you are doing.

+ `python manage.py setup.py install` will install arches into your virtual environment.

+ `python manage.py setup.py develop` will install all extra dependencies needed for development into your virtual environment.

+ `python manage.py packages -o setup_db` will delete and recreate the database, likewise it will _remove all existing data_.

+ `python manage.py es install [-d path_to_destination_directory]` will install ElasticSearch into the indicated location. If no destination is provided, ElasticSearch is placed in the app root directory. Read [[Installing Elasticsearch]] for more.

### Import/Export Commands

+ `python manage.py packages -o import_graphs [-s path_to_json_directory_or_file]` will import Resource Models or Branches in archesjson format. Without `-s`, the command will look to `settings.RESOURCE_GRAPH_LOCATIONS` for directory paths.

+ `import_reference_data -s 'path_to_rdf_file' -ow 'overwrite' or 'ignore' -st 'stage' or 'keep'` will import reference data in skos/rdf format

+ `import_graphs -s 'path_to_graph_or_directory'` will import Resource Models or Branches in archesjson format.

+ `import_business_data -s 'path_to_source_file' -c 'optional_path_to_mapping_file' -ow 'overwrite' or 'append'`
imports business data
    - If no mapping file is indicated, the command will look for a mapping file named the same as the business data file and in the same directory with extension `.mapping` instead of '.csv' or '.json'. If no mapping file is indicated or found, an error will be thrown and import will stop.
    - The `-ow` option determines how resources with duplicate ResourceIDs will be handled.
    - see this ticket for csv file guidelines https://github.com/archesproject/arches/issues/1460

+ `export_business_data -d 'path_to_destination_directory' -f 'csv' or 'json' -c 'path_to_mapping_file' -g 'graph_uuids'`
exports business data to csv or json
     - for csv export a mapping file is required. The exporter will export all resources of the type indicated in the resource_model_id property of the mapping file. The -g parameter will be ignored.
    - for json export no mapping file is required, instead a resource model uuid should be passed into the -g command. The -c parameter will be ignored.

will export graphs (resource models and branches), concepts, or business data to a json file (which could be loaded to another app with `import_json` above. The `-g`, `-c`, and `-r` flags should be followed should be a single string of ids separated by commas, or `'all'`. Note that in a Windows command prompt, `'` should be replaced with `"`.

`create_mapping_file -d 'path_to_destination_directory' -g 'comma separated graph uuids'` will export a mapping file for the indicated graph (this mimics the 'Create Mapping File' command from the Arches Designer UI).

`import_mapping_file -s 'path_to_mapping_file'` will import a mapping file for a particular resource model. This will be used as the export mapping file for a resource by default (e.g. for search export).

##### Export Examples

_export a single graph_

`python manage.py packages -o export_business_data -d 'single_graph.json' -g 'ccbd1537-ac5e-11e6-84a5-026d961c88e6'` (You can find the id in the url when viewing the resource model or branch in question in Arches.)

_export all resources to a single file_

`python manage.py packages -o export_business_data -d 'all_resources.json' -r 'all'`

_export all graphs, concepts, and resources_

`python manage.py packages -o export_business_data -d 'everything.json' -g 'all' -c 'all' -r 'all'` **[Can this be considered a full db dump? It looks like all of the pieces--cards, forms, etc.--are included... -AC 3-17-17]**

## Useful Django CLI Commands

`python manage.py runserver`

Run the Django dev server. Add `0.0.0.0:8000` to explicitly set the host and port (this may be necessary when using remote servers, like an AWS EC2 instance).

`python manage.py collectstatic`

Collects all static files and places them in a single directory. Generally only necessary in production. Also allows all static files to be [hosted on another server](https://docs.djangoproject.com/en/1.10/howto/static-files/deployment/#serving-static-files-from-a-cloud-service-or-cdn).

Full `manage.py` commands are documented [here](https://docs.djangoproject.com/en/1.10/ref/django-admin/#available-commands).
    