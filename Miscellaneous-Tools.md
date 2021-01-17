### Miscellaneous tools

#### **dicomanonymizer.m**

* Simple script; simply run, and select all dicom file(s) to anonymize, and the script will output a folder with duplicates of the dicoms stripped of all identifying information.

#### **DicomViewer.m**

Use: View MRI volume as a series of slices. Click to move forward a slice or click into the command window and enter ctrl-C to terminate the program.

```Matlab
IMG_PREFIX='~/Documents/MATLAB/curr_branch/MATLABprototyping/Data/EdwardsData/E008953S0004I00'; %Change this to the image prefix for each dicom file
COLORMAP=bone; % standard=parula, ex) bone, gray, jet
NUMBER_OF_SLICES=252; %Change this value to the number of slices
%% Click any key to continue through; Click into cmd window and use ctrl-C to exit early
```

> Slider values: IMG\_PREFIX, COLORMAP, NUMBER\_OF\_SLICES
> * IMG\_PREFIX: change IMG\_PREFIX to the naming convention that the _structural MRI_ dataset uses, before the 3 digit numerical identifier (for example, Kathleen's data is listed as IM\_0001, IM\_0002, IM\_0003, and so forth. Kathleen's IMG_PREFIX is then IM\_0, because the last 3 digits are iterated over by the program.)
> * COLORMAP simply sets the color profile for the images. See matlab documentation for alternate possible colormaps.
> * NUMBER\_OF\_SLICES simply denotes the number of slices in the volume to iterate through.