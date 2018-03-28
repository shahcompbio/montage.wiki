<a name="creatingViews"></a>
## Creating Visualizations

<img src="https://github.com/shahcompbio/montage/blob/master/images/create_view.png" align="right" />

To get started, you can use the **Create View** option under the **Create** tab in the side panel. You will then step through a series of input panels to specify the following:

<img src="https://github.com/shahcompbio/montage/blob/master/images/ic-data.png" width="40px" align="left" />

### Data

* Data Source - select the sample(s) you wish to visualize
* Data Type - select the type of data you wish to visualize (corresponds to the `caller` value in the input data)
* Dataset Title - choose a descriptive title for your dataset

<img src="https://github.com/shahcompbio/montage/blob/master/images/ic-datafilter.png" width="40px" align="left" />

### Data Filter

You can use this panel to filter your stored data prior to being visualized. The panel presents filter widgets (either thresholds for numerical data or lists for categorical data) for each data field that you configured on system setup (see [Configuring data in the Montage web interface](https://github.com/shahcompbio/montage/wiki/Loading-data#configData)). You can click on the cogwheel icon to change the configuration. Leaving the Data Filter panel blank will result in no data filtering (i.e. all data specified in the Data panel will be plotted).

<img src="https://github.com/shahcompbio/montage/blob/master/images/ic-viewfilter.png" width="40px" align="left" />

### Region Filter

* Gene - specify gene names to use as filters; only data overlapping these genes will be visualized
* Coordinate list - specify the genomic regions to use as filters; only data overlapping these regions will be visualized

**Note** - These Region Filters were used in an earlier version of Montage and do not currently work with single cell genomic data provided in the sample_data directory.

<img src="https://github.com/shahcompbio/montage/blob/master/images/ic-view.png" width="40px" align="left" />

### View

Select one of the available visualization types. After selecting a view, you will be able to configure the axis dimensions for most plots. Click `Finish` to generate the visualization.

<a name="viewTypes"></a>
## Visualization Types

### Scatter Plot 

This is a standard scatterplot, but with histograms indicating the frequency of values along each axis. If you choose a field in the `subsets` dropdown menu, the data points will be coloured according to the categories for that field and a legend will be auto-generated.

### Violin Plot

This view reveals the distribution of values across the y-axis dimension. The median (green line) and first and third quantiles (red lines) are indicated. Data can be subdivided across categories by specifying a field for the x-axis dimension. It can be further subdivided by choosing a field in the `subsets` dropdown menu. 

### Chip Heatmap

This is a representation of the single cell chip itself, where the `column` and `row` values are parsed from the `sample_plate` field in the [input quality control data file](https://github.com/shahcompbio/montage/wiki/Loading-data#inputData). Each cell of the matrix corresponds to a single cell on the chip. You can specify which field to map to the colour heat encoding (e.g. total mapped reads). 

### Cellscape 

This plot is derived from Maia Smith's original [CellScape](https://bioconductor.org/packages/release/bioc/html/cellscape.html) developed in Dr. Sohrab Shah's lab (see details in the [Nature Methods paper](https://www.nature.com/articles/nmeth.4303)). Each row in the heatmap corresponds to a single cell and the copy number predictions per cell are displayed along the genomic x-axis. Segment colours indicate the copy number states - blue (deletion), grey (neutral), or orange (gain). 

Key features:

* There a *mini-map* on the right that provides an overview of the whole data set
* A zoomed-in view of the cells within the mini-map's draggable selection area are plotted in the main heatmap
* Cells are ordered according to the integer rank values found in the `all_heatmap_order` field in the [input quality control file](https://github.com/shahcompbio/montage/wiki/Loading-data#inputData)
* Hovering or clicking on a row in the main heatmap retrieves the more detailed copy number data for the corresponding cell
* In the detailed view, black lines correspond to the [copy number segments](https://github.com/shahcompbio/montage/wiki/Loading-data#inputData) vertically positioned by their `integer_median` values; coloured dots correspond to the [copy number bins](https://github.com/shahcompbio/montage/wiki/Loading-data#inputData) vertically positioned by their `integer_copy_scale` values and coloured by their `state` values
* A dropdown menu in the upper right provides options to export ids of selected cells or images of the selected cells' copy number views, or to clear the cell selections
* **Note** - Due to the small plotting area, the mini-map only displays sub-sampled data (every *nth* cell is plotted); however, the mini-map's selection area represented a slice of the full data set and all cells within that slice are displayed in the main heatmap

<a name="componentView"></a>
## Component View - Editing + Adding Data, Filters, and Views

<img src="https://github.com/shahcompbio/montage/blob/master/images/component_view_single.png" align="right" />

The upper left corner of Montage provides a graphical overview of the dashboard's current *components* - datasets, filters, and views - enabling you to quickly see how the components are connected.

### Editing components

Clicking on a component exposes its configuration panel under the **Modify** tab in the side panel. 

* **View editing** Clicking on a view icon allows you to configure the corresponding view; drop-down menus for the `x-axis`, `y-axis`, and `subsets` fields are shown where applicable.
* **Filter editing** Clicking on either the data filter (green circle) or region filter (green triangle) icon allows you to configure these filters; changes to thresholds or categorical selections are reflected in the plotted data immediately (Note: the region filter is currently disabled for single cell data)
* **Data editing** Clicking on a dataset icon allows you to change attributes of the data used in the dashboard

<img src="https://github.com/shahcompbio/montage/blob/master/images/add_view.png" align="right" />

### Adding components

You can **add a new view** by clicking on the dataset icon or on either of the filter icons. If you add the view to the dataset, then you will be prompted to create new filters. If you create the view from the region filter, then the same filters will be applied to all plots.

You can **add a new dataset** by clicking on either of the filter icons. The connected plots will then display data for all input datasets (this is equivalent to modifiying the sample_id list in the dataset configuration itself). Note: merging datasets like this is not compatible with the current chip heatmap view. 

<a name="facades"></a>
## Facades

<img src="https://github.com/shahcompbio/montage/blob/master/images/facade.png" align="right" />

A facade is a temporary filter created by a user selection in one of the plots. A dashboard can only have one facade at a time. 

Generally, a facade is created by interacting with the plot, for example through brush selection in the scatterplot or cell selection in the chip heatmap. The properties of the facade are shown in a pill-shaped textbox in the title bar of the source plot. These filters are then propagated to all other views, limiting the plotted data to just the subset that satisfies the filter. The only exception is CellScape, which does not generate facades.

<a name="templates"></a>
## Creating + applying dashboard templates

<img src="https://github.com/shahcompbio/montage/blob/master/images/create_template.png" align="right" /> 

### Creating a template
Once you have built a collection of views, you can save the dashboard as a **template** by selecting the **Create Template** option from the **Share** drop-down menu on the upper right of the Montage interface. You will then be prompted for a template **Title**, **Description**, and **Tags**. 

### Automatic application of a template
Once you have created at least one template, you can automatically apply this template to data loaded into Elasticsearch. To do so, you first create a file containing information about the dashboards you wish to auto-generate; specifically, the file should contain the following **tab separated fields**:

* dashboard title - a title for your dashboard (e.g. `My test dashboard`)
* tags - a comma separated list of strings to use to organize your dashboards in the **Browse** panel (e.g. `[D1, D2]`)
* template title - the title of the template you wish to apply - must match the title you gave the template upon creation (e.g. `My template`)
* description - a description of your dashboard (e.g. `This is my first test dashboard`)
* sample_ids - a comma separated list of the sample_ids to use when creating the dashboard (e.g. `[S100, S101]`)

You can then run the following Python loading script with your text file to import the dashboards:
```
source ~/pythonenv/bin/activate
cd <MONTAGE_REPO_DIR>/scripts/
python elasticsearchloader/published_dashboards_loader.py -i dashboards.txt
```

Once complete, the **Browse** tab in the side panel will be automatically populated with the entries in your input dashboards file. Dashboards are organized in a hierarchy first grouped by template title and then by tag. 

<a name="sharing"></a>
## Sharing a dashboard

You can create a shareable link to a current dashboard by selecting the **Share Link** option from the **Share** drop-down menu on the upper right of the Montage interface. These links preserve the dashboard in its current configuration, including any facades.
