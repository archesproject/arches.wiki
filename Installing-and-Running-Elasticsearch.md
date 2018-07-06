_**NOTE: June 11, 2018 - This page is no longer maintained, and will be removed in the future. Please see [Arches and Elasticsearch](https://arches.readthedocs.io/en/stable/arches-and-elasticsearch/) in the official documentation.**_

### Using Arches to Install Elasticsearch

The easiest way to install Elasticsearch is to use a command that comes with Arches. Once you have installed Arches (either with `pip` or from this repo), activate your virtual environment, enter your app/project root directory (the one that contains `manage.py`), run 

    python manage.py es install

and Elasticsearch will be installed in the root folder. You can specify an alternate destination for the installation by using the `-d` argument. For example

    python manage.py es install -d C:\Projects

will result in a new directory `C:\Projects\elasticsearch-5.2.1` from which you'll be able to run Elasticsearch.

#### Running Elasticsearch

To start Elasticsearch from a command line, run

    path/to/elasticsearch-5.2.1/bin/elasticsearch

This will take over the terminal output, so you may want to open a new terminal to run it. Or on Linux and macOS you can add `-d` to the command to run Elasticsearch in the background.

On Windows (desktop), it may just be easiest to double-click the `elasticsearch.bat` file found in `elasticsearch-5.2.1\bin`. To properly set up Elasticsearch as a background service on Windows, [check out this documentation](https://www.elastic.co/guide/en/elasticsearch/reference/5.2/windows.html).

---

To check and make sure Elasticsearch is running correctly, use

    curl localhost:9200

(on any operating system). You should get a JSON response that includes "You Know, For Search..."

For more information about running the service (and all things Elasticsearch), visit the official [ElasticSearch documentation](https://www.elastic.co/guide/en/elasticsearch/guide/current/running-elasticsearch.html).

> **Note 1** By default, ElasticSearch 5.2.1 uses 2gb of memory (RAM). For basic development purposes, we have found it to run well enough on 1gb. Use `ES_JAVA_OPTS="-Xms1g -Xmx1g" ./bin/elasticsearch -d` to set the memory allotment on startup ([read more](https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html)). You can use the same command to give **more** memory to ElasticSearch in a production setting.

> **Note 2** If you are watching the console output after you start up ElasticSearch, you may notice `Cluster health status changed from [RED] to [YELLOW]`. "Yellow" status is an indicator that you only have one node running in the cluster, and ElasticSearch will not be able to make replicas. Further resources: [background](http://chrissimpson.co.uk/elasticsearch-yellow-cluster-status-explained.html), [specifically about ES on AWS](http://chrissimpson.co.uk/using-elasticsearch-on-amazon-ec2.html), and a [stack overflow question](https://stackoverflow.com/questions/35717790/how-to-add-a-new-node-to-my-elasticsearch-cluster) with straightforward instructions for adding a node.

> **Note 3** Some users have reported getting this error right after starting ElasticSearch: `org.elasticsearch.bootstrap.StartupException: java.lang.IllegalStateException: No match found`. Upgrading to 5.2.2 seems to fix this problem, as described in [this ES issue](https://github.com/elastic/elasticsearch/issues/23218).

### Using An Independent Elasticsearch Installation

You may want to use an existing installation of Elasticsearch, or integrate with something like [Amazon Elasticsearch Service](https://aws.amazon.com/elasticsearch-service/), or perhaps create a new instance using the normal [Elasticsearch installation process](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html). In any case, you will need to locate the config file `elasticsearch.yml` and add the following two lines to the end of it:

    script.inline: true
    script.indexed: true

Note that Elasticsearch defaults to running on port 9200, and Arches will find it there without any trouble. If you need to run ES on a different port, add the following to your Arches `settings.py` or `settings_local.py` file:

    ELASTICSEARCH_HTTP_PORT = XXXX # new port number
    ELASTICSEARCH_HOSTS = [{'host': 'localhost', 'port': ELASTICSEARCH_HTTP_PORT}]

If you have Elasticsearch running on a different host, update the `'host'` directive accordingly and make sure the external host will allow connections to your IP through whatever port is in use. 

### AWS AMI Available With Two ES Nodes Installed

If you can use AWS and Ubuntu Xenial, then you may want to begin with an AMI we have available. The AMI is in the US West (Oregon) region, its id is `ami-56e44f2e` and name is `es-5.2.1-two-nodes`. If you are going to use both nodes (which are configured to work together in the same cluster), use >= a t2.large instance and run `source /home/ubuntu/esstart.sh`. To use a single instance, you'll need >= a t2.medium instance and run `/usr/share/elasticsearch/node1/bin/elasticsearch -d`.