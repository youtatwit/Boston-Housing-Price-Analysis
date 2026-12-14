# Boston Single Family Property Assessments

Tony You DATA 3125 Data Science Fundamentals Fall 2026

[Final report (PDF)](Boston_Neighborhood_Report.pdf) · [Word editible report](Boston_Neighborhood_Report.docx) · [Analysis ipynb](Codes/Boston_Neighborhood_Analysis.ipynb)

City of Boston R1 single family property assessment data (for fiscal years 2015 to 2026) was used for this analysis. Each data row corresponds to one property in one fiscal year. The city assessment (in dollar terms) is the variable of interest.

| Question(s) | Approach | Outcome |
| --- | --- | --- |
| Which property characteristic is most closely related to property value? | (Week 7 – SciPy – analyse each variable separately) | Living space was most highly related (R-squared 0.517). Second was number of full bathrooms (R-squared 0.311). The city-wide regression suggested that for every extra 100 sq ft, property value rose by ~$85,900. |
| How do average property assessments differ between areas? | (Week 13 – pandas – combine data and select rows; calculate medians) | Median assessments for FY2026 were $641,200 in Dorchester and $755,850 in West Roxbury. [Statistics (counts and medians)](Data/neighborhood_summary.csv) are given for all 21 areas on the map. |
| What are the patterns in city-wide property assessments? | (Week 8 – plot line graph) | Mean and median property assessments rose by 103.1% and 101.5% respectively between FY2015 and FY2026. |
| Can we improve model performance by fitting a separate model for each area? | (Week 9 – pandas – apply model training and testing process; iterate over areas to fit separate models) | For the same set of 6,084 properties used for testing, the MAPE reduced to 14.4% (from 43.7%), median absolute percentage error reduced to 10.9% (from 32.9%) and MAE reduced to $125,815 (from $357,529). |

## Execute analysis

Please retain both the main project directory and its sub-directories. Use a Python 3.12 installation (with the relevant packages) to execute the following. From the project directory execute:

```bash
python -m pip install jupyterlab pandas==2.2.3 matplotlib==3.10.8 scipy scikit-learn==1.8.0
```

```bash
python -m jupyterlab Codes/Boston_Neighborhood_Analysis.ipynb
```

Then re-start the JupyterLab kernel and execute all cells in the notebook. Note that this notebook contains all the data required to perform the analysis and re-create the four graphs in the ‘[Graph](Graph/)’ sub-directory.

The model fitted in the notebook uses one FY2026 entry per property. Five variables are analysed. Data is divided into an 80% training set (seed = 42) and 20% test set. Within the training set a further division is made to compare city-wide and area-specific models. Validation shows that MAPE reduces to 15.2% from 45.0%. Following re-fitting of the model using all training data, 15 areas have sufficient numbers (≥100) of properties in their training sets. For the remaining 41 test properties, the city-wide model was used. This model’s performance relates to properties not seen during model training (i.e. FY2026 properties).

## Data and processing

Below is output from analysing all 366,169 suitable property years. Using Pandas it is possible to directly import (from a [gzipped file](Data/single_family.csv.gz)) the data. Here, only the [first 20 FY2026 entries](Data/example_rows.csv) (after merging with area information) are shown.

Information about the [initial data download](Data/source_files.csv) (shown below) provides details of the 12 yearly data uploads along with links to download them from City. By placing these files in the ‘Data/raw/’ sub-directory and executing the [processing notebook](Codes/Prepare_Assessments.ipynb), the above analysis can be re-created. During processing, data is processed to select just single family properties. Column headers and values are then made consistent. Duplicate entries are removed. Annual data is then combined. Some [summary statistics](Data/cleaning_counts.csv) are given below. Note that the [neighbourhood information](Data/parcel_neighborhoods.csv) used here was specifically created for this analysis. For each FY2026 property, a point was selected within its boundary and a corresponding planning area ‘neighbourhood’ boundary identified. Processing extends beyond that undertaken during lecture sessions. The analysis combines property data with area information using a left join on property ID. Of the 30,441 FY2026 properties, 30,438 found a matching area. Those properties which did not find a match were retained for use in deriving city-wide statistics.

Note that neither property owners’ names nor property addresses are provided in the data. Variables analysed are: property living space area; property lot area; number of bedrooms; number of full bathrooms; and year of construction. Areas are used both to determine area-specific medians and to fit area-specific models for regression analysis.
