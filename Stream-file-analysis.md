A `StreamInterface` class is provided to streamline extracting information .stream files, which contain the unmerged indexing output of _CrystFEL_. 

#### Unit cell distributions
For the unit cell distributions of the imaged crystals (similar to _CrystFEL_'s Unit Cell Explorer): 
```
from stream_interface import *
st = StreamInterface("example.stream", cell_only=True)
st.plot_cell_parameters()
```
will produce the following plot:
![150027266-6d39dbe7-deff-416a-ada3-03b13c6d9559](https://user-images.githubusercontent.com/6363287/154587903-3dbf9982-9702-4038-8566-6427e6ba87b0.png)

#### Peakogram and reflection intensity analysis
To produce a peakogram of the reflections' intensity distribution as a function of resolution and a few other useful intensity-analysis plots, use the following lines of code:
```
st = StreamInterface("example.stream") 
st.plot_cell_parameters()
```
By using the default `cell_only=False`, all the reflection information gets stored in the object under the class variable `st.stream_data`. The following plot is produced:
![150027251-55cd962d-aab9-412d-b97c-5b95cf36c5cf](https://user-images.githubusercontent.com/6363287/154587932-ff3db11a-946d-40bc-8b03-589b645cb432.png)

#### Stream editor
A new stream file can be generated from a subset of crystals recorded in the original file. For example, the following lines will select the crystals with a c-axis shorter than 45.5 Å:
```
cells = st.get_cell_parameters()
indices = np.where(cells[:,2]<45.5)[0]
st.write_stream(indices, "select_caxis.stream") 
```