# Proposed enhancements for Neuroglancer
1. Drawing tool that allows the user to draw continuous lines around a shape.
1. Annotation tool to add text to a layer.
1. Get a good set of COMs/brain in the alignment dropdown.
1. CVAT import of annotations - done
    1. Get DK52 CH3 aligned images into CVAT, sections 200 -> 220, 
    1. Normalize them so just the starter cells show up and import into CVAT
    1. Import that section data annotations into CVAT.
    1. Export that CVAT annotation data, rescale then import into Neuroglancer.
    1. Look at the output in Neuroglancer.
1. Upgrade CVAT 
1. Add link in Django that points to CVAT - done