* [GitHub](#github)
* [Outside Hosts](#outside)
* [Shared Copy on JupyterHub](#jupyterhub)
* [Direct Upload](#upload)
* [Large Datasets](#large)

## <a name="github"></a>GitHub

Datasets and the corresponding Jupyter Notebook can be stored in a folder on GitHub. You can then create an [interact link]() for the entire folder. When students click this link, the entire folder will appear on their JupyterHub account. 

## <a name="outside"></a>Outside Hosts

You can store the data on an online host such as Box, Google Drive, or even GitHub. You can then include a cell with this [`download_dataset` function](https://github.com/data-8/connector-instructors/blob/gh-pages/connectortools/utils.py) or have students read the data directly via URL. The [`read_table` function](http://data8.org/datascience/_autosummary/datascience.tables.Table.read_table.html#datascience.tables.Table.read_table) for the [Table](http://data8.org/datascience/tables.html) data structure supports URLs. 

## <a name="jupyterhub"></a>Shared Copy on JupyterHub

Contact us on [Piazza](https://piazza.com/berkeley/other/cs97) if you want your data to be saved in shared folder on JupyterHub directly. Notebooks stored on JupyterHub will be able to access this data. **This is the preferred method for large datasets.**

## <a name="direct"></a>Direct Upload

Students can directly upload data files that you provide them onto their JupyterHub accounts. This method can get messy if notebooks expect the data to be stored at a certain filepath and students upload the files to a different location. Therefore, we recommend using the other methods listed on this page.  

## <a name="large"></a>Large Datasets

For datasets on the order of GB, we recommend that you [contact us](https://piazza.com/berkeley/other/cs97) regarding hosting a [shared copy on JupyterHub](#jupyterhub). You can also use use [outside hosts](#outside) and provide students with a URL to the data, which they can then read into a Table or other data structure. 