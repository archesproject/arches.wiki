Welcome to **Arches** - an open-source, geospatially-enabled software platform for cultural heritage inventory and management, developed jointly by the [Getty Conservation Institute][getty] and [World Monuments Fund][wmf]. The system is freely available for organizations worldwide to download, install, and configure in accordance with their individual needs and without restrictions. Arches is not one single repository; however, an organization could set it up as its own central repository if desired.

This wiki is the main source of documentation for **developers** working with (or contributing to) the Arches project. If this is your first time hearing about Arches, we recommend starting with the [Arches Project website][website].

## Quick navigation

| About Arches             | Project & Community              | Setup Guide          | Technical Documentation                  |
|----------------------------|---------------------------------|-------------------------------|---------------------------|
| [[/images/help.png]] | [[/images/users.png]] | [[/images/tools.png]] | [[/images/database.png]] |
| [[About Snowplow|Snowplow-overview]] | [[Project & Community|Snowplow-project-and-community]]       | [[Setup Guide|Setting-up-Snowplow]] | [[Technical Documentation|Snowplow-technical-documentation]]|
| Introducing Snowplow - why we built it and what it does | About the open-source project, our community and how to contribute | A step-by-step guide to running Snowplow | Detailed technical documentation on Snowplow and its six sub-systems |

[website]: http://http://archesproject.org
[getty]: http://www.getty.edu/conservation
[wmf]: http://www.wmf.org/

## New db schema ##
* Type: {this points to a branch in the branch library, maybe indirectly}
* Id: {some uuid for this branch instance}
* ParentId: {points to the parent branch}
* Document: {JSON document of all the business data this branch collects}
    * EntityTypeId
    * Value

** Role-based QA/QC of business data ('trusted' vs 'untrusted')
** Role-based access to specific resources (Provisional, Published, Privileged)

## API ##
* Tile CRUD Services
    * url: resourceid/tileid
* Form CRUD Services
* CardGroup CRUD Services
* Card CRUD Services
