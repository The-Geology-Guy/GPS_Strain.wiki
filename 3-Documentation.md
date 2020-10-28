## <a name="section3">3&nbsp;&nbsp;&nbsp; DOCUMENTATION</a>

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.1 &nbsp;&nbsp;&#8239; Query Unavco Data](#section3.1)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.2 &nbsp;&nbsp; Calculate Infinitesimal Strain Data](#section3.2)

#### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [3.3 &nbsp;&nbsp; Plotting the Site Data](#section3.3)

> _The process of the entire project is taken from the “Applying GPS strain and earthquake hazard analyses to different regions” course. More information on the full course may be found on [the serc Carlton website](https://serc.carleton.edu/getsi/teaching_materials/gps_strain/overview.html)._

### <a name="section3.1">3.1&nbsp;&nbsp;&#8239; Query Unavco Data</a>

#### from `geo_strain_calculator_local_v2` import `unavco_data`

#### unavco_data(\*\*kwargs)
- `start_time` (optional) -- the starting date in format ‘yyyy-mm-dd’
- `end_time` (optional) -- the ending date in format ‘yyyy-mm-dd’

#### unavco_data(\*\*kwargs).get_stations(self, minlon, maxlon, minlat, maxlat)
> This function returns a data table of all GPS sites within the limits of the longitude and latitude given.

- `minlon` -- the minimum longitude
- `maxlon` -- the maximum longitude
- `minlat` -- the minimum latitude
- `maxlat` -- the maximum latitude

#### unavco_data(\*\*kwargs).site_data(self, sites, \*\*kwargs)
> Generates a pandas dataframe with all of the site information

- `sites` (required) -- the three sites of interest in the form of a list

### <a name="section3.2">3.2&nbsp;&nbsp;&#8239; Calculate Infinitesimal Strain Data</a>

#### from geo_strain_calculator_local_v2 import strain_data

#### strain_data(data_unav)
- `data_unav` (required) -- the data to be processed that was generated from the _unavco_data(**kwargs).site_data(self, sites, **kwargs)_ function.

#### strain_data(data_unav).attribute

| **Attribute**                                                                          	| **Description**                                                                 	|
|----------------------------------------------------------------------------------------	|---------------------------------------------------------------------------------	|
| strain_data(data_unav).primary                                                         	| Returns a summary table                                                         	|
| strain_data(data_unav).deformation_matrix                                              	| Returns the deformation matrix                                                  	|
| strain_data(data_unav).left_stretch_tensor                                             	| Returns the left stretch tensor matrix                                          	|
| strain_data(data_unav).right_stretch_tensor                                            	| Returns the right stretch tensor matrix                                         	|
| strain_data(data_unav).S                                                               	| Returns the stretch tensor                                                      	|
| strain_data(data_unav).stretch                                                         	| Returns a matrix with the calculated stretch                                    	|
| strain_data(data_unav).shear                                                           	| Returns a matrix with the calculated shear                                      	|
| strain_data(data_unav).rotation                                                        	| Returns a matrix with the calculated rotation                                   	|
| strain_data(data_unav).l_rads                                                          	| Longitude and Latitude in radians for the sites of interest.                    	|
| strain_data(data_unav).utm_z                                                           	| UTM zones for each site                                                         	|
| strain_data(data_unav).cm_long0                                                        	| Central Meridian of Zone                                                        	|
| strain_data(data_unav).cm_long0_r                                                      	| Central Meridian of Zone (long0) in radians                                     	|
| strain_data(data_unav).p_z                                                             	| Central meridian of zone to the west (the 'pseudo' zone)                        	|
| strain_data(data_unav).p_z_r                                                           	| Central meridian of zone to the west (the 'pseudo' zone) in radians             	|
| strain_data(data_unav).utm_p_z                                                         	| UTM 'pseudo' zone                                                               	|
| strain_data(data_unav).a_wgs84<br>strain_data(data_unav).b_wgs84                          	| WGS84 datum                                                                     	|
| strain_data(data_unav).k0                                                              	| k0 = 0.9996                                                                     	|
| strain_data(data_unav).e                                                               	| math.sqrt(1-b_wgs84\*\*2/a_wgs84\*\*2)                                              	|
| strain_data(data_unav).e_2                                                             	| ((e * a_wgs84)/b_wgs84)\*\*2                                                      	|
| strain_data(data_unav).n                                                               	| (a_wgs84 - b_wgs84)/(a_wgs84 + b_wgs84)                                         	|
| strain_data(data_unav).rho                                                             	| Calculated rho                                                                  	|
| strain_data(data_unav).nu                                                              	| Calculated nu                                                                   	|
| strain_data(data_unav).p                                                               	| Calculated p                                                                    	|
| strain_data(data_unav).pseudo_p                                                        	| Calculated pseudo p                                                             	|
| strain_data(data_unav).m_comps                                                         	| Matrix Components                                                               	|
| strain_data(data_unav).M                                                               	| Calculated M                                                                    	|
| strain_data(data_unav).k_c                                                             	| Calculated K components                                                         	|
| strain_data(data_unav).t_n_e                                                           	| True Northing and Easting                                                       	|
| strain_data(data_unav).p_n_e                                                           	| Pseudo Northing and Easting                                                     	|
| strain_data(data_unav).w_z                                                             	| Westernmost Zone                                                                	|
| strain_data(data_unav).w_z_avg<br>strain_data(data_unav).w_z_std                          	| Westernmost Zone (mean, std.)                                                   	|
| strain_data(data_unav).utm_w                                                           	| UTM coordinates relative to the westernmost zone, to be used in strain analysis 	|
| strain_data(data_unav).mean_e<br>strain_data(data_unav).mean_n                            	| Center of Triangle                                                              	|
| strain_data(data_unav).sites_r                                                         	| Revised Locations                                                               	|
| strain_data(data_unav).vel_m                                                           	| Velocities converted from mm/yr to m/yr                                         	|
| strain_data(data_unav).M1                                                              	| Matrix 1                                                                        	|
| strain_data(data_unav).M2                                                              	| Matrix 2                                                                        	|
| strain_data(data_unav).M3                                                              	| Matrix 3                                                                        	|
| strain_data(data_unav).M4                                                              	| Matrix 4                                                                        	|
| strain_data(data_unav).M5                                                              	| Matrix 5                                                                        	|
| strain_data(data_unav).n_v_unit                                                        	| North Unit Vector                                                               	|
| strain_data(data_unav).t_v                                                             	| Translation Vector                                                              	|
| strain_data(data_unav).t_v_s                                                           	| Magnitude of translation vector, or speed (m/yr)                                	|
| strain_data(data_unav).t_v_unit                                                        	| Unit Translation Vector                                                         	|
| strain_data(data_unav).n_t_a                                                           	| Angle between north vector and unit trans vector                                	|
| strain_data(data_unav).t_v_azi                                                         	| Azimuth of trans vect (degrees clockwise from north)                            	|
| strain_data(data_unav).M6                                                              	| Matrix M6                                                                       	|
| strain_data(data_unav).e_s                                                             	| Eigen System                                                                    	|
| strain_data(data_unav).e1_2                                                            	| Calculated e1 and e2                                                            	|
| strain_data(data_unav).e1_unit<br>strain_data(data_unav).e2_unit                          	| Calculated e1 and e2 unit eigenvectors                                          	|
| strain_data(data_unav).nv_e1<br>strain_data(data_unav).nv_e2                              	| Angle between north vector and e1/e2 unit eigenvectors (Degrees)                	|
| strain_data(data_unav).e1_azi<br>strain_data(data_unav).e2_azi                            	| Azimuth of e1/e2 unit eigenvectors                                              	|
| strain_data(data_unav).e1_azi_a<br>strain_data(data_unav).e2_azi_a                        	| Alternate Azimuth of e1/e2 unit eigenvectors                                    	|
| strain_data(data_unav).mis_strain                                                      	| Maximum infinitesimal shear strain                                              	|
| strain_data(data_unav).a_strain                                                        	| Area Strain                                                                     	|
| strain_data(data_unav).inv_0<br>strain_data(data_unav).inv_1<br>strain_data(data_unav).inv_2 	| Invariants of the infinitesimal strain rate tensor                              	|
| strain_data(data_unav).M7                                                              	| Matrix 7                                                                        	|
| strain_data(data_unav).M8                                                              	| Matrix 8                                                                        	|
| strain_data(data_unav).M9_1                                                            	| Matrix (m9.1 = m7 dot m2)                                                       	|
| strain_data(data_unav).M9_2                                                            	| Matrix (m9.2 = m8 dot m9.1)                                                     	|
| strain_data(data_unav).M9                                                              	| Matrix 9                                                                        	|

### <a name="section3.3">3.3&nbsp;&nbsp;&#8239; Plotting the Site Data</a>

#### from geo_strain_calculator_local_v2 import strain_viz

#### strain_viz(strain_data)

- `strain_data` (required) -- the data to be processed that was generated from the _strain_data(data_unav)_ function.

<p>&nbsp;</p>

#### strain_viz(strain_data).def_ellipse(self, V)
> Strain Ellipse

_Note: This Python Function is an adaptation of Ondrej Lexa's GitHub repository_

- `V` (required) -- a deformation matrix (works with left or right stretch tensors or even the computed deformation matrix)

<p>&nbsp;</p>

#### strain_viz(strain_data).def_field(self, V, \*\*kwargs)
> Creates a field

- `V` (required) -- a deformation matrix (works with left or right stretch tensors or even the computed deformation matrix)

- `alpha` (optional) -- opacity of the field vectors

<p>&nbsp;</p>

#### strain_viz(strain_data).ellipse_plot(self, \*\*kwargs)
> Plots the Strain Ellipse on a map

- `V` (optional, default == ‘off’) -- a deformation matrix (works with left or right stretch tensors or even the computed deformation matrix)

- `bounds` (optional, default == 0.5) -- padding around the three sites.

- `map_tile_type` (optional, default == 'terrain-background') -- map type, other forms may be used, which may be found here: http://maps.stamen.com/

- `tiler_size` (optional, default == 1) -- the image resolution. This is best to keep between 1 and 10. Use a lower number when testing and use a higher number for a finished product.

- `length` (optional, default == 25) -- the scale length in km.

- `scale_loc` (optional, default == (0.5, 0.05)) -- (x-coordinate, y-coordinate). The location of the scale.

-  `color_list` (optional, default == ['g', 'b', 'r']) -- list of colors to assign to each of the GPS sites.

- `arrows` (optional, default == ‘show’) -- set parameter equal to ‘off’ for no arrows to appear on the map.

- `loc` (optional, default == ‘upper center’) -- set the legend location.

- `savefig` (optional) -- set this parameter equal to a string with an appropriate file type (png, jpg) to save the map.

<p>&nbsp;</p>

#### strain_viz(strain_data).strain_map_full(self, \*\*kwargs)
> Plots the strain ellipse on a map with legend and title

- `V` (optional, default == ‘off’) -- a deformation matrix (works with left or right stretch tensors or even the computed deformation matrix)

- `bounds` (optional, default == 0.5) -- padding around the three sites.

- `map_tile_type` (optional, default == 'terrain-background') -- map type, other forms may be used, which may be found here: http://maps.stamen.com/

- `tiler_size` (optional, default == 1) -- the image resolution. This is best to keep between 1 and 10. Use a lower number when testing and use a higher number for a finished product.

- `length` (optional, default == 25) -- the scale length in km.

- `scale_loc` (optional, default == (0.5, 0.05)) -- (x-coordinate, y-coordinate). The location of the scale.

-  `color_list` (optional, default == ['g', 'b', 'r']) -- list of colors to assign to each of the GPS sites.

- `arrows` (optional, default == ‘show’’) -- set parameter equal to ‘off’ for no arrows to appear on the map.

- `loc` (optional, default == ‘upper center’) -- set the legend location.

- `size` (optional, default == 10) -- size of the reference velocity arrow in mm.

- `label` (optional, default == ‘10 mm/yr’) -- legend title for the velocity arrow referece.

- `scale_arrow` (optional, default == 40) -- used to scale the arrows either larger or smaller to fit better on the map.

- `title` (optional, default == "GPS Triangle-Strain Map Using UNAVCO PBO Data") -- the title of the map.

- `fontsize` (optional, default == 24) -- the font size for the map title.

- `ha` (optional, default == ‘left’) -- horizontal alignment for the map title.

- `va` (optional, default == ‘center’) -- vertical alignment for the map title.

- `savefig` (optional) -- set this parameter equal to a string with an appropriate file type (png, jpg) to save the map.

<p>&nbsp;</p>

#### strain_viz(strain_data).map_symbol(self, e1, e2, \*\*kwargs)
> Plots map symbol

- `e1` (required) -- e1 value

- `e2` (required) -- e2 value

- `rot` (required) -- the negative of the e2 azimuth (_not sure why, but putting a negative sign in front of the e2 azimuth works).

- `old_range` (optional, default == [0.1, 300]) -- the maximum and minimum nano-strain to scale the data around.

- `new_range_a` (optional, default == [40, 80]) -- the maximum and minimum sizes of the contraction arrows.

- `new_range_b` (optional, default == [10, 15]) -- the maximum and minimum sizes of the elongation arrow.

- `max_strain` (optional, default == 300) -- the maximum nano-strain to scale the data around.

- `min_strain` (optional, default == 0.1) -- the minimum nano-strain to scale the data around.

<p>&nbsp;</p>

#### strain_viz(strain_data).symbol_map(self, \*\*kwargs)
> Plots map symbol on a map

- `e1` (required) -- e1 value

- `e2` (required) -- e2 value

- `e_rot` (optional, default == 0) -- the negative of the e2 azimuth (_not sure why, but putting a negative sign in front of the e2 azimuth works).

- `old_range` (optional, default == [0.1, 300]) -- the maximum and minimum nano-strain to scale the data around.

- `new_range_a` (optional, default == [40, 80]) -- the maximum and minimum sizes of the contraction arrows.

- `new_range_b` (optional, default == [10, 15]) -- the maximum and minimum sizes of the elongation arrow.

- `max_strain` (optional, default == 300) -- the maximum nano-strain to scale the data around.

- `min_strain` (optional, default == 0.1) -- the minimum nano-strain to scale the data around.

- `V` (optional, default == ‘off’) -- a deformation matrix (works with left or right stretch tensors or even the computed deformation matrix)

- `bounds` (optional, default == 0.5) -- padding around the three sites.

- `map_tile_type` (optional, default == 'terrain-background') -- map type, other forms may be used, which may be found here: http://maps.stamen.com/

- `tiler_size` (optional, default == 1) -- the image resolution. This is best to keep between 1 and 10. Use a lower number when testing and use a higher number for a finished product.

- `length` (optional, default == 25) -- the scale length in km.

- `scale_loc` (optional, default == (0.5, 0.05)) -- (x-coordinate, y-coordinate). The location of the scale.

-  `color_list` (optional, default == ['g', 'b', 'r']) -- list of colors to assign to each of the GPS sites.

- `arrows` (optional, default == ‘off’’) -- set parameter equal to ‘show’ for arrows to appear on the map.

- `loc` (optional, default == ‘upper center’) -- set the legend location.

- `savefig` (optional) -- set this parameter equal to a string with an appropriate file type (png, jpg) to save the map.

<p>&nbsp;</p>

#### strain_viz(strain_data).symbol_map_full(self, \*\*kwargs)
> Plots a map symbol on a map with a legend and title

- `e1` (required) -- e1 value

- `e2` (required) -- e2 value

- `e_rot` (optional, default == 0) -- the negative of the e2 azimuth (_not sure why, but putting a negative sign in front of the e2 azimuth works).

- `old_range` (optional, default == [0.1, 300]) -- the maximum and minimum nano-strain to scale the data around.

- `new_range_a` (optional, default == [40, 80]) -- the maximum and minimum sizes of the contraction arrows.

- `new_range_b` (optional, default == [10, 15]) -- the maximum and minimum sizes of the elongation arrow.

- `max_strain` (optional, default == 300) -- the maximum nano-strain to scale the data around.

- `min_strain` (optional, default == 0.1) -- the minimum nano-strain to scale the data around.

- `V` (optional, default == ‘off’) -- a deformation matrix (works with left or right stretch tensors or even the computed deformation matrix)

- `bounds` (optional, default == 0.5) -- padding around the three sites.

- `map_tile_type` (optional, default == 'terrain-background') -- map type, other forms may be used, which may be found here: http://maps.stamen.com/

- `tiler_size` (optional, default == 1) -- the image resolution. This is best to keep between 1 and 10. Use a lower number when testing and use a higher number for a finished product.

- `length` (optional, default == 25) -- the scale length in km.

- `scale_loc` (optional, default == (0.5, 0.05)) -- (x-coordinate, y-coordinate). The location of the scale.

-  `color_list` (optional, default == ['g', 'b', 'r']) -- list of colors to assign to each of the GPS sites.

- `arrows` (optional, default == ‘off’’) -- set parameter equal to ‘show’ for arrows to appear on the map.

- `loc` (optional, default == ‘upper center’) -- set the legend location.

- `title` (optional, default == "GPS Triangle-Strain Map Using UNAVCO PBO Data") -- the title of the map.

- `fontsize` (optional, default == 24) -- the font size for the map title.

- `ha` (optional, default == ‘left’) -- horizontal alignment for the map title.

- `va` (optional, default == ‘center’) -- vertical alignment for the map title.

- `savefig` (optional) -- set this parameter equal to a string with an appropriate file type (png, jpg) to save the map.