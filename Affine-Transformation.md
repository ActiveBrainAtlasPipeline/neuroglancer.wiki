1. Structures from 3 reference brains (MD589, MD594, and MD585) are outlined by anatomists.
1. The coordinates from those structures are used to created a set of averaged structures which is the Atlas.
1. Yuncong used a virtual 3D space with units in 10microns. For example, the origin Yuncong derived for structure 3N_L is: [-165.58293065 -127.18518508  -38.94194041] 
1. That origin gets transformed into the COM in the Atlas box space with:
<pre>
 center = (origin + ndimage.measurements.center_of_mass(volume))
 com = atlas_box_center + center * atlas_raw_scale / atlas_box_scales
</pre>
1. Where:
    1. atlas_box_size=(1000, 1000, 300) # Arbitrary size of the box we are using
    1. atlas_box_scales=(10, 10, 20) # scales for Neuroglancer of the box
    1. atlas_raw_scale=10 # raw Yuncong scale of 10microns
    1. atlas_box_center = atlas_box_size / 2 # The center of our "Atlas Box"
1. resulting in: [-135.44472549 -108.49438786  -13.52838526] and this is placed in the database as the center of mass for the Atlas structure 3N_L
1. All the remaining structure COMs are computed with the same procedure.
