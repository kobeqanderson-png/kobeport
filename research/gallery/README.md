# Histology wall

The gallery joins 200 microscopy views into a continuous zoomable collage. Each row uses a common height calculated from the source aspect ratios. Rounded device-pixel boundaries keep adjacent tiles flush during pan and zoom. The first view fills the stage; Overview fits the whole collage. Select an image to inspect its caption.

wall-data.js lists the displayed views and their source dimensions. stains/overview.webp and more-stains/overview.webp each contain 100 thumbnails in manifest order, ten per row. On zoom, the viewer loads the corresponding individual WebP. The two whole-section reconstructions use the existing display assets. Raw acquisitions remain in the microscopy archive.
