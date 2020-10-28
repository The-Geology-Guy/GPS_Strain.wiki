## <a name="section2">2&nbsp;&nbsp;&nbsp; EXAMPLES USING UNAVCO DATA</a>

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.1 &nbsp;&nbsp;&#8239; Site Selection](#section2.1)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.1.0 &nbsp;&nbsp; California](#section2.2.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.1.1 &nbsp;&nbsp;&#8239; Utah](#section2.2.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2 &nbsp;&nbsp; Mapping the Sites](#section2.2)

##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2.0 &nbsp;&nbsp; GPS Sites ['AC11', 'AC44', 'AC53']](#section2.2.0)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2.1 &nbsp;&nbsp;&#8239; GPS Sites ['P550', 'PPBF', 'P615']](#section2.2.1)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2.2 &nbsp;&nbsp; GPS Sites ['P146', 'P142', 'P090']](#section2.2.2)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2.3 &nbsp;&nbsp; GPS Sites ['WIKR', 'AC75', 'AC33']](#section2.2.3)
##### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [2.2.4 &nbsp;&nbsp; GPS Sites ['P116', 'P088', 'COON']](#section2.2.4)

> _The process of the entire project is taken from the “Applying GPS strain and earthquake hazard analyses to different regions” course. More information on the full course may be found on [the serc Carlton website](https://serc.carleton.edu/getsi/teaching_materials/gps_strain/overview.html)._

### <a name="section2.1">2.1&nbsp;&nbsp;&#8239; Site Selection</a>

### <a name="section2.1.0">2.1.0&nbsp;&nbsp; California</a>

``` python
# This query used approximate latitudes and longitudes that encompass Alaska 
# (https://gist.github.com/jakebathman/719e8416191ba14bb6e700fc2d5fccc5)
california_sites = unavco_data().get_stations(-124.6509000000, -114.1315000000, 32.512100000, 42.012600000)

# Show the site data as a pandas dataframe
california_sites

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/California.png)

### <a name="section2.1.1">2.1.1&nbsp;&nbsp;&#8239; Utah</a>

``` python
# This query used approximate latitudes and longitudes that encompass Alaska 
# (https://gist.github.com/jakebathman/719e8416191ba14bb6e700fc2d5fccc5)
utah_sites = unavco_data().get_stations(-114.0504000000, -109.0462000000, 36.998200000, 41.999300000)

# Show the site data as a pandas dataframe
utah_sites

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/Utah.png)

### <a name="section2.2">2.2&nbsp;&nbsp;&#8239; Mapping the Sites</a>

### <a name="section2.2.0">2.2.0&nbsp;&nbsp; GPS Sites ['AC11', 'AC44', 'AC53']</a>

``` python
# Define the three GPS Sites of interest
sites = ['AC11', 'AC44', 'AC53']

# Use the 'site_data' function under the 'unavco_data' class to get the site data 
# This will provide the mean velocity of the sites over the previous 365 days
our_sites = unavco_data().site_data(sites)

# Instantiate strain_data using the sites of interest
strain_output = strain_data(our_sites).output_data()

# Show the primary data table (this table is in reference to Dr. Vincent Cronin's course excel file)
strain_output.primary_data

``` 

>![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC11.png)

``` python
# Instantiate the strain_viz class to use the site data queried earlier
strain_viz_0 = strain_viz(our_sites)

# Show a strain ellipse map with more information and auto-generated components
strain_viz_0.strain_map_full(V=strain_output.left_stretch_tensor, tiler_size=10, size=5, 
                             label='5 mm/yr', scale_arrow=25, hei_=2, length=35, bounds=0.275)

```

<p align="center"><img src="https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC11_strain.jpg" width=800/></p>

``` python
# Plot the entire map with components.
strain_viz_0.symbol_map_full(V=strain_output.left_stretch_tensor, 
                             e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                             e_rot=-strain_output.e2_azi, tiler_size=10, 
                             old_range=[0.1, 100], max_strain=100, min_strain=0.1,
                             hei_=2, size=5, label='5 mm/yr', scale_arrow=25, 
                             length=35, bounds=0.275)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/AC11_symbol.jpg)


### <a name="section2.2.1">2.2.1&nbsp;&nbsp;&#8239; GPS Sites ['P550', 'PPBF', 'P615']</a>

``` python
# Define the three GPS Sites of interest
sites = ['P550', 'PPBF', 'P615']

# Use the 'site_data' function under the 'unavco_data' class to get the site data 
# This will provide the mean velocity of the sites over the previous 365 days
our_sites = unavco_data().site_data(sites)

# Instantiate strain_data using the sites of interest
strain_output = strain_data(our_sites).output_data()

# Show the primary data table (this table is in reference to Dr. Vincent Cronin's course excel file)
strain_output.primary_data

```

>![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P550.png)

``` python
# Instantiate the strain_viz class to use the site data queried earlier
strain_viz_1 = strain_viz(our_sites)

# Show a strain ellipse map with more information and auto-generated components
strain_viz_1.strain_map_full(V=strain_output.left_stretch_tensor, tiler_size=8, map_tile_type='terrain', 
                             size=15, label='15 mm/yr', scale_arrow=70, hei_=2, length=100, bounds=0.7)

```
<p align="center"><img src="https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P550_strain.jpg" width=800/></p>


``` python
# Plot the entire map with components.
strain_viz_1.symbol_map_full(V=strain_output.left_stretch_tensor, 
                             e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                             e_rot=-strain_output.e2_azi, tiler_size=8, 
                             old_range=[0.1, 100], max_strain=100, min_strain=0.1,
                             map_tile_type='terrain', size=15, label='15 mm/yr', 
                             scale_arrow=70, hei_=2, length=100, bounds=0.7)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P550_symbol.jpg)

### <a name="section2.2.2">2.2.2&nbsp;&nbsp; GPS Sites ['P146', 'P142', 'P090']</a>

``` python
# Define the three GPS Sites of interest
sites = ['P146', 'P142', 'P090']

# Use the 'site_data' function under the 'unavco_data' class to get the site data 
# This will provide the mean velocity of the sites over the previous 365 days
our_sites = unavco_data().site_data(sites)

# Instantiate strain_data using the sites of interest
strain_output = strain_data(our_sites).output_data()

# Show the primary data table (this table is in reference to Dr. Vincent Cronin's course excel file)
strain_output.primary_data

```

>![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P146.png)

``` python
# Instantiate the strain_viz class to use the site data queried earlier
strain_viz_2 = strain_viz(our_sites)

# Show a strain ellipse map with more information and auto-generated components
strain_viz_2.strain_map_full(V=strain_output.left_stretch_tensor, tiler_size=10, size=5, 
                             label='5 mm/yr', scale_arrow=25, length=40, bounds=0.175)

```

<p align="center"><img src="https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P146_strain.jpg" width=800/></p>

``` python
# Plot the entire map with components.
strain_viz_2.symbol_map_full(V=strain_output.left_stretch_tensor, 
                             e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                             e_rot=-strain_output.e2_azi, tiler_size=10, 
                             old_range=[0.1, 50], max_strain=50, min_strain=0.1,
                             size=5, label='5 mm/yr', scale_arrow=25, 
                             length=40, bounds=0.175)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P146_symbol.jpg)

### <a name="section2.2.3">2.2.3&nbsp;&nbsp; GPS Sites ['WIKR', 'AC75', 'AC33']</a>

``` python
# Define the three GPS Sites of interest
sites = ['WIKR', 'AC75', 'AC33']

# Use the 'site_data' function under the 'unavco_data' class to get the site data 
# This will provide the mean velocity of the sites over the previous 365 days
our_sites = unavco_data().site_data(sites)

# Instantiate strain_data using the sites of interest
strain_output = strain_data(our_sites).output_data()

# Show the primary data table (this table is in reference to Dr. Vincent Cronin's course excel file)
strain_output.primary_data

```

>![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/WIKR.png)

``` python
# Instantiate the strain_viz class to use the site data queried earlier
strain_viz_3 = strain_viz(our_sites)

# Show a strain ellipse map with more information and auto-generated components
strain_viz_3.strain_map_full(V=strain_output.left_stretch_tensor, tiler_size=10, size=5, label='5 mm/yr', 
                             scale_arrow=25, length=30, bounds=0.2)

```

<p align="center"><img src="https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/WIKR_strain.jpg" width=800/></p>

``` python
# Plot the entire map with components.
strain_viz_3.symbol_map_full(V=strain_output.left_stretch_tensor, 
                             e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                             e_rot=-strain_output.e2_azi, tiler_size=10, 
                             old_range=[0.1, 100], max_strain=100, min_strain=0.1,
                             size=5, label='5 mm/yr', scale_arrow=25, 
                             scale_loc=(0.5, 0.05), length=30, bounds=0.2)

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/WIKR_symbol.jpg)

### <a name="section2.2.4">2.2.4&nbsp;&nbsp; GPS Sites ['P116', 'P088', 'COON']</a>

``` python
# Define the three GPS Sites of interest
sites = ['P116', 'P088', 'COON']

# Use the 'site_data' function under the 'unavco_data' class to get the site data 
# This will provide the mean velocity of the sites over the previous 365 days
our_sites = unavco_data().site_data(sites)

# Instantiate strain_data using the sites of interest
strain_output = strain_data(our_sites).output_data()

# Show the primary data table (this table is in reference to Dr. Vincent Cronin's course excel file)
strain_output.primary_data

```

>![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P116.png)

``` python
# Instantiate the strain_viz class to use the site data queried earlier
strain_viz_4 = strain_viz(our_sites)

# Show a strain ellipse map with more information and auto-generated components
strain_viz_4.strain_map_full(V=strain_output.left_stretch_tensor, tiler_size=10, size=1, label='1 mm/yr', 
                             scale_arrow=5, map_tile_type='terrain', scale_loc=(0.5, 0.125), 
                             length=15, bounds=0.125)

```

<p align="center"><img src="https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P116_strain.jpg" width=800/></p>

``` python
# Plot the entire map with components.
strain_viz_4.symbol_map_full(V=strain_output.left_stretch_tensor, 
                             e1=strain_output.e1_2[0], e2=strain_output.e1_2[1], 
                             e_rot=-strain_output.e2_azi, tiler_size=10, 
                             old_range=[0.1, 50], max_strain=50, min_strain=0.1,
                             map_tile_type='terrain', size=1, label='1 mm/yr', 
                             scale_arrow=5, scale_loc=(0.5, 0.13), 
                             length=15, bounds=0.125, save_fig='P116_symbol.jpg')

```

![image](https://github.com/The-Geology-Guy/GPS_Strain/blob/main/images/Finished_Maps/P116_symbol.jpg)