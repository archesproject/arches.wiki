## Arches CLI

**NOTE: June 7, 2018 - This page is no longer maintained, and will be removed in the future. Please visit the [Command Line Reference](https://arches.readthedocs.io/en/stable/command-line-reference/) section of the official documentation.**

+ [Installation Commands](#installation-commands)
+ [Import Commands](#import-commands)
+ [Export Commands](#export-commands)
+ [Function/DataType/Widget Commands](#functiondatatypewidget-commands)
+ [Useful Django Commands](#useful-django-commands)

This page serves as a quick reference guide for working with Arches through a command prompt. Along with default Django commands, a good deal of Arches operations have been added to `manage.py`. In a command prompt, [activate your virtual environment](Dev-Installation#4-activate-the-virtual-environment), then run the following commands from your root app directory (the one that contains `manage.py`).

_All file or directory path parameters (`-s`, `-c`, `-d`) should be absolute paths._

### Installation Commands

Read [[Developer Installation]] for the full development installation procedure. Only use the installation commands below if you know what you are doing.

+ `python setup.py install` 
    - install arches into your virtual environment.

+ `python setup.py develop`
    - install all extra dependencies needed for development into your virtual environment.

+ `python manage.py packages -o setup_db`
    - delete and recreate the database, likewise this command will _remove all existing data_.

+ `python manage.py es install [-d path_to_destination_directory]`
    - installs ElasticSearch into the indicated location. If no destination is provided, ElasticSearch is placed in the app root directory. Read [[Installing and Running Elasticsearch]] for more.

### Import Commands

+ `python manage.py packages -o import_graphs [-s path_to_json_directory_or_file]`
    - imports Resource Models or Branches in archesjson format. Without `-s`, the command will look to `settings.RESOURCE_GRAPH_LOCATIONS` for directory paths.

+ `python manage.py packages -o import_reference_data -s 'path_to_rdf_file' -ow 'overwrite' or 'ignore' -st 'stage' or 'keep'`
    - imports reference data in skos/rdf format

+ `python manage.py packages -o import_business_data -s 'path_to_source_file' -c 'optional_path_to_mapping_file' -ow 'overwrite' or 'append' [--create_concepts 'create' or 'append'] -bulk/--bulk_load `

    - Parameter Explanation
        * Always required
            * s - the path to the source file you are importing
            * ow - this option determines how resources with duplicate ResourceIDs will be handled. This option only applies to csv import. json import overwrites data. It will no modify existing data within a card or node.
        * Conditionally required
            * c - the path to the mapping file. If no mapping file is indicated, the command will look for a mapping file named the same as the business data file and in the same directory with extension `.mapping` instead of '.csv' or '.json'. If no mapping file is indicated or found, an error will be thrown and import will stop. The mapping file tells Arches how to map the columns from your csv file to the nodes in your resource graph.
        * Optional 
            * -bulk/--bulk_load - Bulk load values into the database.  By setting this flag the system will use Django's [bulk_create](https://docs.djangoproject.com/en/dev/ref/models/querysets/#bulk-create) operation. The model's `save()` method will not be called, and the `pre_save` and `post_save` signals will not be sent. 
            * create_concepts - creates or appends concepts and collections to your rdm according to the option you select. `create` will create concepts and collections and associate them to the mapped nodes. `append` will append concepts to the existing collections assigned to the mapped nodes and create collections for nodes that do not have an assigned collection.
    - see our [readthedocs documentation](https://arches4.readthedocs.io/en/latest/import-export/#uploading-a-csv-to-arches) for CSV formatting requirements
    - Additional Shapefile Requirements
        * Your geometry node mapping must have a `file_field_name` value of 'geom'
        * Shapefile needs to be in wgs84
        * Shapefile can be zipped or unzipped

+ `python manage.py packages -o import_business_data_relations -s 'path_to_relations_file'`
    - Imports resource to resource relations.

### Export Commands

+ `python manage.py packages -o export_graphs -d 'path_to_destination_directory' -g graphid, 'branches', 'resource_models', 'all'`
    - Exports resource models and/or branches

+ `python manage.py packages -o export_business_data -d 'path_to_destination_directory' -f 'csv' or 'json' -c 'path_to_mapping_file' -g 'resource_model_uuid' -single_file`
    - Parameter Explanation
        * Always required
            * d - the path to the destination directory you would like your export files to be saved to.
            * f - the file format you would like your export to be in, currently the only to valid parameters are 'csv' and 'json'
        * Conditionally required
            * g - (Required for json export) the resource model ID whose instances you would like to export
            * c - (Required for csv export) the path to the mapping file you would like to use for your csv export.
        * Optional
            * single_file - (Only applicable to csv export) Use this parameter if you'd like to export your grouped data to the same csv file as the rest of your data.
    - exports business data to csv or json depending on the -f parameter specified
    - for csv export a mapping file is required. The exporter will export all resources of the type indicated in the resource_model_id property of the mapping file. The -g parameter will be ignored.
    - for json export no mapping file is required, instead a resource model uuid should be passed into the -g command. The -c parameter will be ignored.
    - Note that in a Windows command prompt, `'` should be replaced with `"`

+ `python manage.py packages -o save_system_settings -d 'path_to_destination_directory'`
    - saves system settings to json file that can be imported with your package.

+ `python manage.py resources remove_resources` 
    - removes all resources from your database, but leaves the all resources models, branches, thesauri, and collections intact.

+ `python manage.py packages -o create_mapping_file -d 'path_to_destination_directory' -g 'comma separated graph uuids'` 
    + export a mapping file for the indicated graph (this mimics the 'Create Mapping File' command from the Arches Designer UI).

+ `python manage.py packages -o import_mapping_file -s 'path_to_mapping_file'`
    + imports a mapping file for a particular resource model. This will be used as the export mapping file for a resource by default (e.g. for search export).

#### Examples

##### export business data to csv

`python manage.py packages -o export_business_data -f 'csv' -c 'path_to_mapping_file'`

Exports all business data of the resource model indicated in the mapping file. Two files are created. The first file contains one row per resource (if you resources all have the same geometry type this file can be used to create a shape file in QGIS or other program). The second file contains the grouped attributes of your resources (for instance, alternate names, additional classifications, etc.).

Note: By default, mapping files generated from Arches have the export key set to 'false'.  Be sure to update the flags to 'true' as appropriate. If you dont make that modification, the csv output will only include the ResourceID.

##### export business data to json

`python manage.py packages -o export_business_data -f 'json' -g 'resource_model_id'`

Exports all business data of the passed in resource_model_id to json.

##### export business data to shapefile

`python manage.py export shp -t 'name_of_db_view' -d 'output_directory'`

|||
| ---- |-------------|
| `-t` | A resource instance database view |
| `-d` | The destination directory for point, line, and polygon shapefiles, created when the command is run.      |

### Ontology Commands

##### load an ontology or ontology extension

`python manage.py load_ontology [-s <path to ontology>] [-x <path to extension>] [-r/--reload] [-vn <version number>]`

|||
| ---- |-------------|
| `-s` | Path to new ontology xml file to load |
| `-x` | Path to ontology extension xml file to load. You'll be prompted to choose which existing ontology you would like to extend |
| `-r/--reload` | Reload ontology. You'll be prompted to choose which ontology to reload |
| `-vn` | If loading a new ontology or adding an extension, you must supply a version number.  |


### Function/DataType/Widget Commands

#### Functions

+ `python manage.py fn list`
    + List all currently registered functions.

+ `python manage.py fn register --source <path to your function's .py file>`
    + Register a newly created function. These `.py` files should sit in your projects `functions` directory.

+ `python manage.py fn unregister -n 'Sample Function'`
    + Unregister a function. Use the function name that is returned by `fn list`.

#### DataTypes

+ `python manage.py datatype list`
    + Lists all currently registered datatypes.

+ `python manage.py datatype register –source /Users/me/Documents/projects/mynewproject/mynewproject/datatypes/wkt_point.py`
    + Registers a new datatype, in this example as defined in `wkt_point.py`.

+ `python manage.py datatype update –source /Users/me/Documents/projects/mynewproject/mynewproject/datatypes/wkt_point.py`
    + Update a datatype, necessary anytime changes are made to your datatype's properties. 

+ `python manage.py datatype unregister -d 'wkt-point'`
    + Unregisters datatype, in this example a datatype named `wkt-point`.

#### Widgets

+ `python manage.py widget list`
    + Lists all currently registered widgets.

+ `python manage.py widget register –source /Users/me/Documents/projects/mynewproject/mynewproject/widgets/wkt_point.json`
    + Registers a new widget, in this example defined in `wkt_point.json`.

+ python manage.py widget update –source /Users/me/Documents/projects/mynewproject/mynewproject/widgets/wkt_point.json
    + Update a widget, necessary anytime changes are made to your widget's json definition.

+ `python manage.py widget unregister -n 'wkt-point-widget'`
    + Unregister a widget, in this example named `wkt-point-widget`.

### Useful Django Commands

+ `python manage.py runserver`
    - Run the Django dev server. Add `0.0.0.0:8000` to explicitly set the host and port, which may be necessary when using remote servers, like an AWS EC2 instance. More about that [here](https://docs.djangoproject.com/en/1.10/ref/django-admin/#runserver).

+ `python manage.py collectstatic`
    - Collects all static files and places them in a single directory. Generally only necessary in production. Also allows all static files to be [hosted on another server](https://docs.djangoproject.com/en/1.10/howto/static-files/deployment/#serving-static-files-from-a-cloud-service-or-cdn).

Full `manage.py` commands are documented [here](https://docs.djangoproject.com/en/1.10/ref/django-admin/#available-commands).