# Arches v4 Import/Export

_**NOTE: June 7, 2018 - This page is no longer maintained, and will be removed in the future. Please visit [Resource Import/Export](https://arches.readthedocs.io/en/stable/import-export/) in the official documentation.**_

Fundamentally, import support in two formats:

1. **Rich JSON interchange format:**
  * Intended to support robust ETL and lossless data migration from source to arches.  Will be defined in more detail separately, but based on the format used within arches for passing resource instances within the application.  Will support arches 3 to arches 4 migration.

2. **Generic flat-file upload:**
  * Will require mapping flat file column structure to nodes within a target resource graph.  We will build UI to support creation of a mapping between a given source flat file structure to target arches graph.  One nicety will be to auto-build a csv template based on nodes within a given resource graph that an end user can populate and then upload.

Decisions:
We will assume that each row in each csv represents one and only one resource type.  Therefore, there will be a separate csv for (optionally) uploading relationships between individual resources.

When uploading resources from csv (or JSON) we need to account for how to handle values powered by RDM.  CSV's in particular must support using labels as the passed-in value.

We will have a concept of import/export configurations library.  That is a library of pas-created csv import or export mappings that can be re-used on a given import or export operation.


## Potential Import/Export Use Cases ##
* Backup/restore wholesale
* Import/Export resource class definitions (graph, forms, reports)
* Schema and data to roll into another Arches instances
* Export for desktop GIS analysis
* Import/Export RDM to SKOS/SPARQL
* Move branch into branch library
* Import/Update attributes of an existing resource (append or replace attributes)
* Rollback import/update of attributes and/or resources
* Export resource instances to shp/csv/json/geojson/archesfile
* Import resource instances from shp/csv/json/geojson/archesfile (containing one or multiple resource types)
* Include URIs in import/export of CRM classes/properties/RDM data
