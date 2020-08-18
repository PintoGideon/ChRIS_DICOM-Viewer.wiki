### Why use image Segmentation?

In brain MRI analysis, image segmentation is commonly used for measuring and visualizing the brain's anatomical structures, for
analyzing brain changes, for delineating pathological reasons and for surgical planning and image guided interventions.

Over the last few decades, the rapid development of noninvasive
brain imaging technologies have opened new horizons in analysing and studying the brain anatomy and function. Enormous progress in accessing brain injury and exploring brain anatomy has been made using magnetic resonance image (MRI).

Clinicians would have to manually extract information from complex MRI datasets which was soon replaced by inventions in computerized methods to improve disease diagnosis.

Brain MRI segmentation is an essential task in many clinical applications because it influences the outcome of the entire analysis. This is because different processing steps rely on accurate segmentation of anatomical regions.

### Basic concepts of Image segmentation

An image can be defined as a function I (i,j) in 2D space or I (i,j,k) in 3D space, where i = 0,....,M-1, j=1,....,N-1 and k=0,....,D-1 denote spatial coordinates.

The values of the functions I(i,j,k) and I(i,j) are intensity values and are typically represented by a gray scale {0,....,255} in MRI of the brain.

Each images consists of a finite set of image elements called pixels in 2D space or voxels in 3D space. Each image is uniquely specified by its intensity value and its coordinates (i,j) for pixels and (i,j,k) for voxels where i is the image row number, j is the image column number and k is the slice number in the volumetric stack.

### Image Segmentation

The goal of image segmentation is to divide an image into a set of semantically meaningful homogeneous and non-overlapping regions of similar attributes such as intensity, depth , color or texture. Fundamental components of structural brain MRI analysis include the classification of MRI data into specific tissue types and the identification and description of specific anatomical structures. 

Classification means to assign to each element in the image a tissue class, where the classes are defined in advance. The problem of segmentation and classification are interlinked because segmentation implies a classification., while a classifier implicitly segments an image.

In case of Brain MRI, image elements are typically classified into three main tissue types.

a. White Matter
b. Grey Matter
c. Cerebrospinal Fluid (CSF)

The main difference between 2D and 3D image segmentation is in the processing elements, pixels / voxels, respectively and their 2D and 3D neighborhoods.


Reference: MRI Segmentation of the Human Brain: Challenges,
Methods, and Applications by Ivana DespotoviT, Bart Goossens, and Wilfried Philips








 






