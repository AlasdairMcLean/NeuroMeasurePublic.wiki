1. Segmentscaler.m
> Uses thresholding of intensity values of structural MRI and a very very simplified 4-directional raycasting method to determine edges of skull. Any edges detected beyond the skull (measured by significant intensity change in very small space) is considered to likely be the boundary of two tissue types, or boundary of tissue and space (in the case of brain folds and inter-dura space). Outputs a figure with the MRI image and red markers on each pixel noted as part of the skull, and an additional figure with the same MRI image and red markers on each detected tissue boundary.
Use:

```Matlab
SLICE=95; %sample slice. In the future, ignore this value and run a loop over the entire code iterating through all slices. create a matrix full of the outputs, and play through them using implay()
%set constants:
IMG_PREFIX='Data/IM_0';%Change this value to the prefix for the MRI files being used. Must be consistent for ALL data being used. If you pulled this from github, DON'T CHANGE
STARTSLICE=1; %change this number if you only want to render above a certain slice
STOPSLICE=165; %for the most part, don't change this number unless you only want to render below a certain slice

%  %  % "slider" values
Xstart=75; % startpoint for the horizontal runs- value determined empirically from MRI scan
Xend=200; % endpoint for the horizontal runs- value determined empirically from MRI scan
Ystart=70; % startpoint for the vertical runs- value determined empirically from MRI scan
Yend=185; % startpoint for the vertical runs- value determined empirically from MRI scan
tissueTHRESHOLD=0.25; %multiplier %standard: 0.25 range: 0-1
distTHRESHOLD=3; %standard: 3 range: 1+
chgeTHRESHOLD=0.2; %standard: 0.2 range:0-1
%  %  %
```

> Slider Values: Xstart, Xend, Ystart, tissueTHRESHOLD, distTHRESHOLD, chgeTHRESHOLD
> * change SLICE value to the slice that you wish to segment.
> * change IMG\_PREFIX to the naming convention that the _structural MRI_ dataset uses, before the 3 digit numerical identifier (for example, Kathleen's data is listed as IM\_0001, IM\_0002, IM\_0003, and so forth. Kathleen's IMG_PREFIX is then IM\_0, because the last 3 digits are iterated over by the program.)
> * change STARTSLICE and STOPSLICE to the slices you wish to render in the MRI volume for segmenting an entire volume.
> * I recommend leaving the slider values alone for the first run, then slowly changing them as you need to calibrate the segmentation.
> * Xstart and Xend are the startpoints for the left and right of the skull. You can certainly make them equal to 0 and the width, but it's more efficient if you can trim the outer edges of the picture somewhat.
> * Ystart and Yend are the same as Xstart and Xend but refer to margin on the top and bottom of the image.
> * tissueTHRESHOLD is the threshold value for the MRI intensity value we have to surpass before we consider the highlighted pixel to be a skull/brain tissue boundary.
> * distTHRESHOLD prevents several pixels being placed in a row, and instead places the point at the maximum change of every distTHRESHOLD points. For example, for distTHRESHOLD=3, we will only see a maximum of one marker every 3 pixels.
> * chgeTHRESHOLD is the threshold value for the amount of change we have to see in order to mark the point as a tissue boundary.
