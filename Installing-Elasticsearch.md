Elasticsearch is a standalone search engine that Arches uses to retrieve data from your database. You can either use an external instance of Elasticsearch (which is recommended for production) or use an Arches CLI command to install Elasticsearch within your app.

### Installing Elasticsearch Within Arches

This is generally not recommended for production, but it's the easiest way to get Arches up and running. Just run

    python manage.py packages -o setup_elasticsearch

and Elasticsearch will be installed... _(where exactly? right now it's within the local clone of the repo, but when people are pip installing, I don't think we have decided yet where this will go -AC 2/17)_.

### Using Elasticsearch Outside of Arches

Installing Elasticsearch outside of Arches is straight-forward and instructions can be found [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html). Once installed, you will need to locate the config file `elasticsearch.yml` and add the following two lines to the end of it:

    script.inline: true
    script.indexed: true

Note that Elasticsearch defaults to running on port 9200, and Arches will find it there without any trouble. If you need to run ES on a different port, add the following to your `settings.py` or `settings_local.py` file:

    ELASTICSEARCH_HTTP_PORT = XXXX # new port number
    ELASTICSEARCH_HOSTS = [{'host': 'localhost', 'port': ELASTICSEARCH_HTTP_PORT}]

If you have Elasticsearch running on a different host, update the `'host'` directive accordingly and make sure the external host will allow connections to your IP through whatever port is in use. 