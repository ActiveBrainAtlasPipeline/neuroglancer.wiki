### Neuroglancer help for end users
### Help topics are arranged by location on the window, starting with the top left and moving clockwise around the screen.
### Top left
#### Layers
1. Layers can define a view channels, an atlas, shell or annotation layers. To adjust a setting of a view, you need to first select it. This is accomplished by using the mouse and clicking inside one of the rectangular boxes near the top left of the screen. If you click on the 'X' within the box, the layer will be hidden. To unhide the layer, simply reclick the 'X'. 
1. To completely remove a layer, do control click within the rectangular box. Once you do this, the layer is gone and if you want it back, 
you'll need to add the layer back.
1. To create a new layer for an image channel, or for the atlas, or for the shell. Follow these instructions:
    1. Image channel - Click the plus sign next to the right of the rectangular boxes.
    1. This will show the source matrix on the right. 
    1. Look for the 'precomputed://' text box
    1. In that text box type: `https://activebrainatlas.ucsd.edu/data/DKXX/neuroglancer_data/C1`
    1. Subsitutue 'DKXX' for the brain you want and also substitute 'C1' for the channel you want, e.g., C1 or C2 or C3
    1. With your cursor at the end of that data url you just typed above, hit enter twice. This will pull up that channel. If you don't see anything, it may be because the layer is too dark or it is out of zoom.
1. To create a new annotation layer, folow these instruction: 
    1. Hold control down and click on the plus sign. This creates a local annotation layer where you can add points, ellipsis, lines or boxes.
    1. To start adding points, the 'Annotation' tab should be highlighted

1. When you click within the layer box, that sets the layer as the active layer. Once a layer is active, you can control the settings with the 'Source', 'Render', 'Seg.', and 'Annotations' tabs on the right side of the program.
1. Layer controls
    1. Selecting and going to source, rendering, annotations
    1. Hiding - toggling view
    1. Removing
1. Creating new layer
    1. Pre-computed layer
    1. Annotation layer
   
#### x,y,z coordinates
1. Cycling through x,y,z coordinates with the cursor

### Top right
1. Name of URL
1. Saving
1. New
1. JSON 
1. Help

#### Right side matrices
1. Source
    1. Top source matrix
    1. Bottom matrix
    1. Fetch rotation matrix   
1. Rendering
    1. opacity
    1. min
    1. max
    1. invert
    1. brightness
    1. contrast
    1. gamma
    1. linlog
1. Annotation
    1. color
    1. point
    1. bounding box
    1. line
    1. ellipsoid
    1. Export to CSV
    1. Import to CSV
    1. List of annotations 
       1. sorting
       1. x,y,z coordinates
       1. description
    1. Selection box in lower right
       1. previous selection
       1. pin selection
       1. close selection box   
       1. adding a description to an annotation
       
#### Command mouse and keyboard commands
1. Zoom in and out
1. Min max icons for each quadrant
1. Drag image through coordinates
