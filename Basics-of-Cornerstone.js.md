Some important concepts to note:

### Enabled Element

In cornerstone, an enabled element is an HTML DOM node (typically a DIV) which cornerstone display an interactive medical image inside of.

Steps to display an image:

1. Reference the cornerstone js library file via a script tag in a web page

2. Reference the JS file for one or more image loaders that cornerstone will use to actually load the pixel data.

3. Add an element to the DOM that will be used to display the image inside of.


4. Use CSS to position the element on the page along with the desired width and height.

5. Call the enable() api to prepare the element to display images.

6. Load an image using the loadImage() api.

7. Display the image using the displayImage() api

### Image Loader

An ImageLoader is a JS plugin responsible for taking an ImageId for an image and returning the corresponding pixel data for that image to cornerstone.

General Flow to the image id:

1. ImageLoaders register themselves with cornerstone to load specific ImageId url schemes.

2. The application requests to load an image using the loadImage() api.

3. The ImageLoader will return a promise which will resolve with the corresponding Image Object once it has obtained the pixel data.





