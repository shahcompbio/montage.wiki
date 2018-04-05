Montage is a web application that uses an Elasticsearch backend and is deployed as an Elasticsearch plugin. 

<a name="require"></a> 
## Requirements:

* **[Elasticsearch 2.4.x](https://www.elastic.co/downloads/past-releases)** - We recommend [Elasticsearch 2.4.6](https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-6); Montage is not currently compatible with Elasticsearch 5+
* **Maven**
* **Java 1.8+**
* **Python 2.7**
* **virtualenv**

<a name="startingES"></a>
## 1. Starting Elasticsearch

1. Download and extract the [Elasticsearch 2.4.6 archive](https://www.elastic.co/downloads/past-releases/elasticsearch-2-4-6).

2. We recommend running Elasticsearch with at least 8G of memory:
    ```
    export ES_HEAP_SIZE=8g
    ```
    ES_HEAP_SIZE can be set to half the available system memory up to maximum of 32GB (see [Heap: Sizing and Swapping](https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html)).

    Once you’ve extracted the Elasticsearch archive file, you can run it as follows (see [Installing and Running Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/guide/current/running-elasticsearch.html)): 
    ```
    cd elasticsearch-<version>
    ./bin/elasticsearch
    ```

3. By default, you should have access to Elasticsearch through a browser at http://localhost:9200/ or via curl:
    ```
    curl 'http://localhost:9200/?pretty'
    ```
    You will see a response like this:
    ```
    {
      "name" : "Tom Foster",
      "cluster_name" : "elasticsearch",
      "version" : {
      "number" : “2.4.6”,
      "build_hash" : "72cd1f1a3eee09505e036106146dc1949dc5dc87",
      "build_timestamp" : "2017-04-24T16:18:17Z",
      "build_snapshot" : false,
      "lucene_version" : “5.5.4”
      },
      "tagline" : "You Know, for Search"
    }
    ```

<a name="buildingES"></a>
## 2. Building and installing the Montage plugin
Montage is deployed as an [Elasticsearch plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.4/index.html).

1. Ensure the configuration is consistent with your system:
    * The `elasticsearch.version` value under properties in the `plugin/pom.xml` file need to match your version of Elasticsearch (i.e. use the `version.number` obtained from running `curl 'http://localhost:9200/?pretty'`).
    * The `elasticsearch.version` and `java.version` values in the `plugin/plugin-descriptor.properties` file need to match your Elasticsearch and Java versions (Java version can be determined by running `java -version` and only the `$major.$minor.$patch` portion of the version string should be used, i.e. "1.7.0", not "1.7.0_79")

2. Install the Elasticsearch [mapper-size](https://www.elastic.co/guide/en/elasticsearch/plugins/2.4/mapper-size.html) plugin:
    * Terminate the Elasticsearch process, if it is running.
    ```
    <ES_INSTALL_DIR>/bin/plugin install mapper-size
    ```
    * You should then see mapper-size in the list of installed plugins:
    ```
    <ES_INSTALL_DIR>/bin/plugin list
    ```

3. Build the Montage plugin:
    ```
    cd <MONTAGE_REPO_DIR>/plugin/
    
    # minify css/js files
    java -jar yuicompressor-2.4.8.jar -o _site/css/main.min.css _site/css/main.css
    java -jar yuicompressor-2.4.8.jar -o _site/js/config.min.js  _site/js/config.js
    ls _site/js/esv*.js | grep -v 'min.js' | xargs java -jar yuicompressor-2.4.8.jar -o '.js$:.min.js'
    ls _site/js/views/esv.*.js | grep -v 'min.js' | xargs java -jar yuicompressor-2.4.8.jar -o '.js$:.min.js'
    
    mvn clean package
    ```

4. Install the Montage plugin:
    * Terminate the Elasticsearch process, if it is running.
    * Ensure any older version of the Montage plugin is removed:
    ```
    <ES_INSTALL_DIR>/bin/plugin remove genomic-plugin
    ```
    * Install the newly build version
    ```
    <ES_INSTALL_DIR>/bin/plugin install file:///<MONTAGE_REPO_DIR>/plugin/target/releases/genomic-plugin-1.0.zip
    ```
    * You should then see genomic-plugin in the list of installed plugins:
    ```
    <ES_INSTALL_DIR>/bin/plugin list
    ```

5. Restart Elasticsearch as described above in [Starting Elasticsearch](#startingES).
    * You should be able to access the plugin in a browser at `http://localhost:9200/_plugin/genomic-plugin/`
    * You now need to load and configure data to use the interface.

<a name="startingKibana"></a>
## 3. Starting Kibana (optional)

[Kibana](https://www.elastic.co/products/kibana) is a powerful interface to Elasticsearch and we recommend using the Sense app to query Elasticsearch instead of using curl from the terminal.

1. [Kibana 4.6.x is compatible with Elasticsearch 2.4.x](https://www.elastic.co/support/matrix#matrix_compatibility). Download and extract the [Kibana 4.6.5 archive](https://www.elastic.co/downloads/past-releases/kibana-4-6-5).

2. Install the Sense app (see [Installing Sense](https://www.elastic.co/guide/en/sense/current/installing.html) for more detail):
    ```
    cd kibana-<version>
    ./bin/kibana plugin --install elastic/sense 
    ```

2. You can then run Kibana like this:
    ```
    cd kibana-<version>
    ./bin/kibana
    ```
3. You should now be able to access Sense with a web browser: 
    ```
    http://localhost:5601/app/sense
    ```

