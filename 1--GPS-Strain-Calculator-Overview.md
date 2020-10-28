## <a name="section1">1&nbsp;&nbsp;&nbsp;&#8239; GPS STRAIN CALCULATOR OVERVIEW</a>

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.1 &nbsp;&nbsp;&#8239; Query UNAVCO API](#section1.1)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.1.0 &nbsp;&nbsp; Query Sites Located in Alaska](#section1.1.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.1.1 &nbsp;&nbsp;&#8239; Get Site Data for Individual Sites](#section1.1.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2 &nbsp;&nbsp;&#8239; Process Site Data](#section1.2)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2.0 &nbsp;&nbsp; Instantiate the 'strain_data' class to be used in Data Analysis](#section1.2.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2.1 &nbsp;&nbsp;&#8239; Pull Strain Data](#section1.2.1)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.2.2 &nbsp;&nbsp; Find the Left Stretch Tensor](#section1.2.2)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3 &nbsp;&nbsp;&#8239; Vizualize the Data](#section1.3)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.0 &nbsp;&nbsp; Instantiate the 'strain_viz' class](#section1.3.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.1 &nbsp;&nbsp;&#8239; Visualize the Strain Ellipse](#section1.3.1)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.2 &nbsp;&nbsp; View the Strain Ellipse on a Map via Cartopy](#section1.3.2)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.3 &nbsp;&nbsp; Strain Ellipse Map with Legend and Data](#section1.3.3)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.4 &nbsp;&nbsp; Plot the Map Symbol](#section1.3.4)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.5 &nbsp;&nbsp; View the Map Symbol on a Map via Cartopy](#section1.3.5)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [1.3.6 &nbsp;&nbsp; Map Symbol plotted with Legend and Strain Ellipse](#section1.3.6)

> _The process of the entire project is taken from the “Applying GPS strain and earthquake hazard analyses to different regions” course. More information on the full course may be found on [the serc Carlton website](https://serc.carleton.edu/getsi/teaching_materials/gps_strain/overview.html)._

> _The Stamen map tile sets are copyright Stamen Design, under a Creative Commons Attribution (CC BY 3.0) license._  

### <a name="section1.1">1.1&nbsp;&nbsp;&#8239; Query UNAVCO API</a>

``` python
from geo_strain_calculator_local_v2 import unavco_data

``` 

### <a name="section1.1.0">1.1.0&nbsp;&nbsp; Query Sites Located in Alaska</a>

``` python
# This query used approximate latitudes and longitudes that encompass Alaska 
# Lat/Lon source: https://gist.github.com/jakebathman/719e8416191ba14bb6e700fc2d5fccc5
alaska_sites = unavco_data().get_stations(-169.9146000000, -129.993000000, 52.596400000, 71.523200000)

# Show the site data as a pandas dataframe
alaska_sites

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/Alaska.png)

### <a name="section1.1.1">1.1.1&nbsp;&nbsp;&#8239; Get Site Data for Individual Sites</a>

``` python
# Define the three GPS Sites of interest
sites = ['AC63', 'AC62', 'AB37']

# Use the 'site_data' function under the 'unavco_data' class to get the site data 
# This will provide the mean velocity of the sites over the previous 365 days
our_sites = unavco_data().site_data(sites)

# Show the site data as a pandas dataframe
our_sites

```

> ![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_vel.png)

### <a name="section1.2">1.2&nbsp;&nbsp;&#8239; Process Site Data</a>

``` python
from geo_strain_calculator_local_v2 import strain_data

```

### <a name="section1.2.0">1.2.0&nbsp;&nbsp; Instantiate the 'strain_data' class to be used in Data Analysis</a>

``` python
# Instantiate strain_data using the sites of interest
strain_output = strain_data(our_sites).output_data()

```


### <a name="section1.2.1">1.2.1&nbsp;&nbsp;&#8239; Pull Strain Data</a>

``` python
# Show the primary data table (this table is in reference to Dr. Vincent Cronin's course excel file)
strain_output.primary_data

```

> ![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_tv.png)

### <a name="section1.2.2">1.2.2&nbsp;&nbsp; Find the Left Stretch Tensor</a>

``` python
# Show the left stretch tensor that will be used when visualizing the data
strain_output.left_stretch_tensor

```
> [output]: array([[1.07685512, 0.12006416], [0.12006416, 0.79994878]])

### <a name="section1.3">1.3&nbsp;&nbsp;&#8239; Vizualize the Data</a>

``` python
from geo_strain_calculator_local_v2 import strain_viz

```

### <a name="section1.3.0">1.3.0&nbsp;&nbsp; Instantiate the 'strain_viz' class</a>

``` python
# Instantiate the strain_viz class to use the site data queried earlier
strain_viz_ = strain_viz(our_sites)

```

### <a name="section1.3.1">1.3.1&nbsp;&nbsp;&#8239; Visualize the Strain Ellipse</a>

``` python
# Visualize only the strain ellipse
strain_viz_.def_ellipse(V=strain_output.left_stretch_tensor)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_strain_ellipse.png)

### <a name="section1.3.2">1.3.2&nbsp;&nbsp; View the Strain Ellipse on a Map via Cartopy</a>

``` python
# Visualize the strain ellipse as it is on a cartopy generated map
strain_viz_.ellipse_plot(V=strain_output.left_stretch_tensor, bounds=0.125)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_strain_map.png)

### <a name="section1.3.3">1.3.3&nbsp;&nbsp; Strain Ellipse Map with Legend and Data</a>

``` python
# Show a strain ellipse map with more information and auto-generated components
strain_viz_.strain_map_full(V=strain_output.left_stretch_tensor, tiler_size=10, bounds=0.125)

```

<p align="center"><img src="https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_strain.jpg" width=800/></p>

### <a name="section1.3.4">1.3.4&nbsp;&nbsp; Plot the Map Symbol</a>

``` python
# Plot the map symbol, the e1_2 values are the max and min horizontal extensions
strain_viz_.map_symbol(strain_output.e1_2[0], strain_output.e1_2[1], rot=-strain_output.e2_azi)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_symbol_only.png)

#### All possible symbols based on <img src="https://latex.codecogs.com/gif.latex?e_{1H}"/> and <img src="https://latex.codecogs.com/gif.latex?e_{2H}"/>

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/Symbol_types.png)

### <a name="section1.3.5">1.3.5&nbsp;&nbsp; View the Map Symbol on a Map via Cartopy</a>

``` python
# View the map symbol on a cartopy generated map
strain_viz_.symbol_map(e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                      e_rot=-strain_output.e2_azi, bounds=0.125)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_symbol_map.png)

### <a name="section1.3.6">1.3.6&nbsp;&nbsp; Map Symbol plotted with Legend and Strain Ellipse</a>

``` python
# Plot the entire map with components. 
# Set the tiler size higher for finished products.
strain_viz_.symbol_map_full(V=strain_output.left_stretch_tensor, tiler_size=10, 
                           e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                           e_rot=-strain_output.e2_azi, bounds=0.125)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC63_symbol.jpg)