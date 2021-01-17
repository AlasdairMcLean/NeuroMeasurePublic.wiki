1. HeatmapQuantification.m (also uses quantgui.m and binmaxmapfind.m)
> Uses a basic floodfill algorithm to isolate hotspots from eachother.  The flood-fill algorithm:
>
> Has four conditions: Firstly, for each 'active point', the algorithm looks to all eight sides of the point. If the points adjacent on those sides: 
> 1. Have intensity values equal to or less than the active point
> 2. Have not yet been picked by _any_ other hotspot
> 3. Are above the physiological threshold of 50 uV,
> 4. Has an intensity value _less_ than at least one of three adjacent points closest to the origin (for example, if the potential active point is exactly ten pixels above the hotspot, then the intensity value _must_ be less than at least the pixel on bottom, bottom left, or bottom right)
>
> Then the adjacent point also becomes an 'active point', the original point is removed from the active points, and the process continues until there exist no more active points.
>
> Finally, the script outputs an array of maps. Each map is a binary image that has 1's for points that are within the hotspot, and 0 for all other points.

Use:

```Matlab
function HotspotQuantification(heatmap)
```

> Input: heatmap
> * heatmap - an image of the MEP hotspots (interpolated). I used GridData's cubic interpolation to generate them in BasicCluster, but as long as the output is the same, it doesn't matter how you interpolate.

#### **quantgui.m**

> Sets a custom figure window to display heatmap data that was calculated from HospotQuantification.m. Gives multiple functions: 
> 1. User can click on a hotspot and the hotspot will be colored in visually, as well as:
> 2. Displays the maximum MEP amplitude of that hotspot in the side bar
> 3. Displays the total surface area of the hotspot
> 4. Displays the x,y value at which the max amplitude occurs 
> 5. Displays the hotspot number
> 6. Displays the current cursor x,y postition
> 7. Displays the corresponding MEP to the current cursor x,y position on the heatmap.

> Input: 'data' and 'hsimgs'
> * data - the heatmap to plot
> * hsimgs - a matrix of binary images with 1s denoted as within the hotspot and 0s denoted as outside of the hotspot. Hsimgs is created inside of HeatmapQuantification.m and is described above.

#### **binmaxmapfind.m**

> Denovo version of Matlab's imregionalmax command. Finds all points within a binary image that are greater than all 8 surrounding neighbors, and returns an array with the coordinates of each maxima and the corresponding intensity value of that maxima.

```Matlab
function [out]=binmaxmapfind(imgmap)
```

> Input: imgmap
> * imgmap - a 2-dimensional image with singular values at each point. For the purposes of HotspotQuanitifcation, uses an interpolated heatmap.