### Installing Elasticsearch

Arches comes with an easy way to install ElasticSearch. Once you have installed Arches (either with `pip` or from this repo), first enter your app/project root directory (the one that contains `manage.py`), and then run this command 

    python manage.py es install

and ElasticSearch will be installed in the root folder. You can specify an alternate destination for the installation by using the `-d` argument. Generally, we recommend using this option to place ElasticSearch outside of your Arches app. An example command would be something like

    python manage.py es install -d C:\Projects

This will result in a new directory `C:\Projects\elasticsearch-5.2.1` from which you'll be able to run ElasticSearch.

### Running ElasticSearch

To start ElasticSearch from a command line, run

    path/to/elasticsearch-5.2.1/bin/elasticsearch

This will take over the terminal output, so you may want to run ElasticSearch in the background. On Linux and macOS, you can add `-d` to the command to do so. On Windows (desktop), it may just be easiest to double-click the `elasticsearch.bat` file found in `elasticsearch-5.2.1\bin`. To really set up ElasticSearch as a background service on Windows, [check out this documentation](https://www.elastic.co/guide/en/elasticsearch/reference/5.2/windows.html).

---

To check and make sure ElasticSearch is running correctly, use

    curl localhost:9200

(on any operating system). You should get a JSON response that includes "You Know, For Search..."

For more information about running the service (and all things ElasticSearch), visit the official [ElasticSearch documentation](https://www.elastic.co/guide/en/elasticsearch/guide/current/running-elasticsearch.html).

> **Note** By default, ElasticSearch 5.2.1 uses 2gb of memory (RAM). In development, we have found it to run well enough on 1gb. Use `ES_JAVA_OPTS="-Xms1g -Xmx1g" ./bin/elasticsearch -d` to set the memory allotment on startup ([read more](https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html)). You can use the same command to give **more** memory to ElasticSearch in a production setting.

### Using Elasticsearch Outside of Arches

Installing Elasticsearch completely independently of Arches is straight-forward and instructions can be found [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html). Once installed, you will need to locate the config file `elasticsearch.yml` and add the following two lines to the end of it:

    script.inline: true
    script.indexed: true

Note that Elasticsearch defaults to running on port 9200, and Arches will find it there without any trouble. If you need to run ES on a different port, add the following to your Arches `settings.py` or `settings_local.py` file:

    ELASTICSEARCH_HTTP_PORT = XXXX # new port number
    ELASTICSEARCH_HOSTS = [{'host': 'localhost', 'port': ELASTICSEARCH_HTTP_PORT}]

If you have Elasticsearch running on a different host, update the `'host'` directive accordingly and make sure the external host will allow connections to your IP through whatever port is in use. 