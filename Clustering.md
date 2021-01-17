1. BasicCluster.m (utilizes ClusterNode.m, NodeArray.m classes)
> Iterates through every MEP value given, and sorts the MEP into a cluster. If the MEP is not close enough to any clusters that currently exist, a new one is made based on that MEP point. Has several data analytics that are printed to the console after the clustering completes, and finally outputs several visualization/scatterplot/interpolation maps.
>
> Nodes (defined by the ClusterNode.m class) are the defining class structure for the clusters, and have several methods and properties which make them useful.
>
> NodeArrays (defined by the NodeArray.m class) are simply arrays that store nodes for easy iteration and retrieval.

Use:

#### **BasicCluster.m**

```Matlab
MEPcol=18; %17,18 for edwards p-p0 and p-p1 respectively, 4 for kathleen
datafile=xlsread('../Data/EdwardsData/post60trialedwardsdata.xlsx'); %read from given excel file for MEP vals
numrep=200; %value for number of times data was repeated
NODE_THRESH=4; %Maximum distance threshold before a point is considered not within a node
NUM_NODES=100; %Maximum preallocated node space for efficiency
```
> Slider Values: MEPcol, datafile, numrep, NODE\_THRESH, NUM_NODES
> * MEPcol is the numeric column in the excel file that pertains to the MEP amplitudes.
> * datafile holds the dataset. Change the string value to the path/filename for the excel file.
> * numrep is the number of times that the data was repeated for datasets with constant repeated measures. In the case of Kathleen's dataset, where a large cluster of samples exist in the center, this value should be equal to _that_ number of repititions. If unknown, it's much better to overestimate than to underestimate.
> * NODE\_THRESH is the distance threshold for nodes. If a point is greater than NODE\_THRESH units away from the center of a node, then the point is _NOT_ within that node.
> * NUM_NODES is the number of individual clusters sampled. Again, it is better to overestimate here than to underestimate.

#### ClusterNode.m

```Matlab
   properties
      X %COM X for Node
      Y %COM Y for Node
      Z %COM Z for Node
      pts % an array of 3d point coordinates belonging to the node
      curpts % the number of valid points in the node
      maxpts % the number of points the node can currently sustain. Can be increased or decreased using methods below.

function obj = ClusterNode(x, y, z, amp, maxpts)

function d = toOrigin(obj) % calculate the distance of the COM of Node to the origin

function d = toPoint(obj,x,y,z) % calculate the distance of the COM of Node to a given point

function p=nodeadd(obj, ptx,pty,ptz,amp) %add a new point to the node

function o=nodeext(obj,newmax)

function o=nodecat(obj,newmax)

function o=nodetrim(obj) %trims the node to the number of points. Could be useful later for increasing memory efficiency by decreasing overall allocation.

function a=nodemean(obj)

function a=nodemaxa(obj)

function a=nodemina(obj)
```

> Properties
> * properties X, Y, and Z are numeric values holding the coordinates of the centroid of the node.
> * pts is an array that holds the x,y,z and amplitude values for each point in the node.
> * curpts is a value that designates the number of valid points in the node. Note that this is _NOT_ the same as the length of pts. For efficiency reasons, the array is preallocated with multiple (0,0,0,0) value points.
> * maxpts is an initialization value that designates how many (0,0,0,0) value points should be initialized in the array to be later overwritten. Again, as a preallocation method, it's better to overestimate this number than underestimate it.

> Methods
> * ClusterNode is the constructor function, and initializes the node.
> * toOrigin takes the node object, and returns the distance to the origin.
> * toPoint takes the node object and a point, and returns the distance to the given point.
> * nodeadd takes the node object and a point, and adds that point into the node, ensuring to recalculate the centroid and other properties. Throws an error if you try to add a point to a completely full node. Use nodeext to make the node larger.
> * nodeext takes the node object and a value, and extends the array to that value be able to hold more points. Try to limit the use of this function, but is substantially more efficient than just continually adding points to a node past capacity.
> * nodecat takes the node object and a value, and concatenates the array to that value to remove (0,0,0,0) value points. Reduces memory usage, but overall should probably be unneccessary.
> * nodetrim takes the node object and concatenates the array to the current number of points, removing all extraneous (0,0,0,0) value points. Reduces memory usage, but again should probably be unneccesary.
> * nodemean returns the average MEP amplitude for the node.
> * nodemaxa returns the maximum MEP amplitude for the node.
> * nodemina returns the minimum MEP amplitude for the node.

#### **NodeArray.m**

```Matlab
function obj=NodeArray(varargin) %use: FIRST INPUT MUST BE A NODE TO INITIALIZE THE NODEARRAY. Second input is optional, and preallocates a length for the nodes. Default if size isn't specified is 10 nodes.
```

> Input:
> * NodeArray must be initialized with a ClusterNode object, and has an optional second argument that denotes the initial length of the array. If a size is not specified, the default is 10. Again, better to overestimate than underestimate. To access the underlying Node object, use the following syntax: _NodeArray(1).Value_ which will return the Node object.