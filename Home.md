# Welcome

* Database refactor
* Built-in user roles/groups
* Technology updates

## New db schema ##
* Type: {this points to a branch in the branch library, maybe indirectly}
* Id: {some uuid for this branch instance}
* ParentId: {points to the parent branch}
* Document: {JSON document of all the business data this branch collects}
    * EntityTypeId
    * Value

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




** Role-based QA/QC of business data ('trusted' vs 'untrusted')
** Role-based access to specific resources (Provisional, Published, Privileged)



## API ##
* Tile CRUD Services
    * url: resourceid/tileid
* Form CRUD Services
* CardGroup CRUD Services
* Card CRUD Services
* 


### Import/Export ###


## Glossary ##

* Card - A ui construct to manage the smallest unit of business data usually consisting of 1-many nodes (1-3 nodes is common)
* Widget - An html input element designed to manage a specific data type
* Resource/resource
* Branch - A node and all it's subnodes that are direct children of the root node
* Graph Manager - A ui to build and manage nodes and edges within a resource graph
* Configuration Manager - A ui to manage common site configurations (map center, saved queries) as well as manage cards associated with graphs


## Timeline ##
### Jan ###
* Transition repo to GitHub?
* Setup Dev/QA/CI machines
* Testing plan/workflows
* Technology upgrades
* Finalize approach to Dates
* Install Wizard
* Documentation infrastructure
* System Design
    * DB s/w
    * Data model updates?
* UI Mockups
    * App admin

### Feb ###
* System Design
    * Interfaces
    * Tile cache mechanism
    * Auth node for branches
* UI Mockups
    * Resource manager
    * Configuration manager
    * UI revamp
        * forms
        * reports
        * search
* Install wizard
* Configuration manager
* Resource manager
    * Graph constructor
    * Branch library
* Data model implementation
* Import/Export data
    * Migration from v3 to v4

### March ###
* Resource manager
    * Widgets
    * Cards
    * Widget library
* Import/Export business data

### April ###
* Resource manager
    * Forms
    * Functions
    * Function library
    * Reports
* Import/Export business data

### May ###
* UI revamp
    * Forms
    * Reports
    * Home
    * Search
* Map layers (tile)
* Import/Export business data