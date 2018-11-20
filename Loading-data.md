<a name="loadingData"></a>
<a name="inputData"></a>
## 1. Input data files
Montage currently works with three data files for single cell genomes. They can be individual CSV files, or one large h5 file with the three data files.

All data files require column names specified in the first row (see **sample_data** directory for examples):

1. **Single cell quality control (QC) data**: 
    Each row corresponds to a single cell and each column corresponds to a cell attribute.
    
    *Required columns*:
    * cell_id = unique cell identifier
    * all_heatmap_order = integer rank based on hierarchical clustering of copy number data; values in this column are used to order cells in the CellScape heatmap
    * sample_plate = indicates the cell's well row and column position on the chip formatted as `R<row_num>_C<column_num>`

    *Additional columns* used for the Montage QC Dashboard:
    * cell_call = descriptor or code for cell state (e.g. live/dead) based on image analysis
    * experimental_condition = descriptor or code for experiement performed
    * mad_neutral_state = median absolute deviation (MAD) of all bins assigned to the neutral (two-copy) state 
    * MSRSI_non_integerness = median of the segment residuals from the segment integer
    * total_mapped_reads = total number of reads mapped to the reference genome

    Other columns can be added to this file and will be accessible for plotting in the scatter and violin plots.

2. **Copy number segments**:
Each row corresponds to a predicted copy number segment and each column corresponds to an attribute of that segment. Montage works with the output of [HMMcopy](https://www.ncbi.nlm.nih.gov/pubmed/22637570), which has been modified for single cell copy number prediction as described in [Zahn et al., 2017](https://www.ncbi.nlm.nih.gov/pubmed/28068316).

    *Required columns*:
    * cell_id = a unique cell identifier
    * chr = chromosome number
    * start = segment start coordinate
    * end = segment end cooridnate
    * integer_median = median copy number value for the segment
    * state = integer value of copy number state (e.g. 0, 1, 2, ...)

3. **Copy number bins**:
Each row corresponds to a genomic bin and its GC-corrected read count (see [Zahn et al., 2017](https://www.ncbi.nlm.nih.gov/pubmed/28068316) for details of the method).

    *Required columns*:
    * cell_id = a unique cell identifier
    * chr = chromosome number
    * start = bin start coordinate
    * end = bin end cooridnate
    * integer_copy_scale = GC-corrected read count
    * state = integer value of copy number state (e.g. 0, 1, 2, ...)

<a name="inputYaml"></a>
## 2. Input YAML files
Each input data file has a companion YAML file which tells the Python loading scripts how to handle the input values. For example:
```
__PIPELINE_INFO__:
  data_type: generic
__HEADER__:
  caller: single_cell_hmmcopy_seg
  sample_id: <SAMPLE_ID>
  file_format: csv
  field_mapping:
                copy_number: integer_copy_number
                chrom_number: chr
  field_ignore:
                Unnamed: 0
  field_types:
                chr: str
                state: float
                integer_copy_number: int
                end: int
                integer_median: float
                median: float
                cell_id: str
                start: int
                Unnamed: str
``` 
* caller = a name describing the type of data (based on the name of the tool used to 'call' the predictions)
* sample_id = a unique identifier for the source material
* file_format = only `csv` is currently supported
* field_mapping = allows you to specify how you want input column names renamed in the Elasticsearch store
* field_ignore = allows you to indicate which columns to ignore during loading
* field_types = allows you to explicitly specifiy the column's data type (will override Elasticsearch's dynamic typing)

<a name="inputSamples"></a>
## 3. Input sample metadata file
Each row corresponds to a biological sample (source material) and each column corresponds to a sample attribute. **NOTE**: this is a tab delimited file with column names specified in the first row.

*Required columns*:
* sample_id = a unique identifier of the source material
* project = a descriptive project name

<a name="runningScripts"></a>
## 4. Running the Python loading scripts
Python loading code can be found in the **scripts** directory and the following commands use data found in the **sample_data** directory.

1. We recommend using virtualenv and then pip to install the required Python packages:
    ```
    virtualenv ~/pythonenv
    source ~/pythonenv/bin/activate
    pip install -r <MONTAGE_REPO_DIR>/scripts/pip-requires.txt
    ```

2. Ensure Elasticsearch is running (see [Starting Elasticsearch](https://github.com/shahcompbio/montage/wiki/System-setup#startingES)) and start Kibana if installed (see [Starting Kibana](https://github.com/shahcompbio/montage/wiki/System-setup#startingKibana)).

3. The **sample metadata** file can be imported as follows:

    ```
    cd <MONTAGE_REPO_DIR>/scripts/
    python elasticsearchloader/sample_index_loader.py -i <MONTAGE_REPO_DIR>/sample_data/data_files/samples.txt
    ```

    You should then see some data here:
    ```
    http://localhost:9200/sample_index/_search?pretty=1
    ```

4. **Gene annotations** can be imported as follows:
    * Download and extract [Homo_sapiens.GRCh37.66.gtf.gz](http://ftp.ensembl.org/pub/release-66/gtf/homo_sapiens/Homo_sapiens.GRCh37.66.gtf.gz)
    * Run the loader (this will take some time):
    ```
    cd <MONTAGE_REPO_DIR>/scripts/
    python elasticsearchloader/es_import_file.py -x gene_annotations -d reference_type -y <MONTAGE_REPO_DIR>/sample_data/yaml_files/gene_annotations.yaml -i Homo_sapiens.GRCh37.66.gtf --skip-denormalize
    ```

5. The three **data files** (QC, segments, and bins) can be imported sequentially as follows:

    **Single cell quality control data**: 
    ```
    python elasticsearchloader/es_import_file.py -y <MONTAGE_REPO_DIR>/sample_data/yaml_files/qc.yaml -i <MONTAGE_REPO_DIR>/sample_data/data_files/qc.csv
    ```
 
    **Copy number segments**:
    ```
    python elasticsearchloader/es_import_file.py -y <MONTAGE_REPO_DIR>/sample_data/yaml_files/segments.yaml -i <MONTAGE_REPO_DIR>/sample_data/data_files/segments.csv
    ```

    **Copy number bins**:
    ```
    python elasticsearchloader/es_import_file.py -y <MONTAGE_REPO_DIR>/sample_data/yaml_files/bins.yaml -i <MONTAGE_REPO_DIR>/sample_data/data_files/bins.csv
    ```        

6. **Querying and removing indices**

    The [Sense app](https://github.com/shahcompbio/montage/wiki/System-setup#startingKibana) is a useful way to see the progress of your data loading. For example, you can use the following command in the interface to see a list of indices:
    ```
    GET _cat/indices
    ```

    You can query a given index and see the total number of records as `"hits":"total"` like this:
    ```
    GET <index_name>/_search
    {
      "query": {
        "match_all": {}
      }
    }
    ```

    You can also aggregate records by a term, like `caller`, to see the total number of records for each `caller` type (you can compare these numbers to the input file's line count:
    ```
    GET sa501x3f/_search
    {
      "size": 0,
      "aggs": {
        "caller": {
          "terms": {
            "field": "caller"
          }
        }
      }
    }
    ```

    If at some point you encounter loading errors with any of the above three data files or wish to reload a file, you first need to remove the corresponding index, which is named after the `sample_id`. All three files are stored in the same index, so by removing it, you must reload all three files. There are also two indices per `sample_id` in the current Montage version and both need to be removed.

    Using Sense:
    ```
    DELETE <index_name>
    ```

    Or using curl:
    ```
    curl -XDELETE http://localhost:9200/<index_name>
    curl -XDELETE http://localhost:9200/<index_name>_denormalized
    ```

<a name="configData"></a>
## 5. Configuring data in the Montage web interface

1. Open Montage in a browser at `http://localhost:9200/_plugin/genomic-plugin/`

2. The first time you open Montage, you will be automatically prompted to "Configure Data Types". 
    * Click on the toggle button ('Hide'/'Show') for the data set you wish to configure. For the sample data, you only need to configure the `single_cell_qc` data. 
    * Selecting a data type will trigger a query for all the data fields for this data type (i.e. input file columns) and their values, which may take a few minutes. 
    * In the resulting menu, you can choose which fields to 'Hide' or 'Show'. Those marked with 'Show' will be available for plotting. You can also click on the edit icon for an individual field to change the widget type, min/max/default values for the field, etc. 
    * Once complete, save the settings.

3. With your data configured, you are ready to build visualizations. 
