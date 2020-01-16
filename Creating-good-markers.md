# Creating Good Markers

The first thing you should know is that the Marker Creator has a Confidence meter, its purpose is to tell you if your marker will be good or bad, so always check it before creating a marker.

<p align="center">
  <img src="./images/confidence.png">
</p>


#### [If you are in a hurry and don't want to read it all](#conclusion)


## Choosing an image

You can use any image you want, but some characteristics decide if the image is good or not. They are:

- Visual complexity
- Resolution
- The physical marker/image

Let me show you how these three points work using these two images:

<br>
The pinball image:

<p align="center">
  <img width="300px" src="./images/pinball.jpg">
   <br>
   1637 x 2048
</p>

and this minimalist image:

<p align="center">
  <img width="400px" src="./images/mini.jpg">
  <br>
  4000 x 2104
  <br>
  Source: https://en.wikipedia.org/wiki/Minimalist_photography
</p>


<br>

### Visual complexity

The visual complexity of an image is given by the amount of information that it has, for example, the minimalist image has just shades of yellow and black and just three people and a tiny boat, while the pinball has a lot of colors and shapes.

The overflow of information from the pinball image gives the tracking software a lot of interesting points to look for, points that are unique and easy to recognize, these points are called features. So when trying to generate a marker, the pinball image will result in many more features to track than the minimalist.

### Resolution

The size of an image is another factor really important when creating a marker, the resolution defines how detailed the elements are. Big resolutions, like 4K, have a lot of pixels in one image, for example, the minimalist image is 4000 in width and 2104 in height, to get the number of pixels you just multiply the width by the height, resulting in 8.416.000 pixels. 

8 million pixels is a lot of pixels, enough to display even the little elements with great detail and clarity, while a smaller image doesn't have enough pixels, so the elements can become blurred and lose definition.


| <img src="./images/lowRes.png" width="200"/>  |  Resolution: 400 x 210<br>Zoom: 800%<br>Number of pixels:  84.000‬ |
| ------------------- | ------------------- |
|  <img src="./images/hiRes.png" width="200"/> |  <strong>Resolution: 4000 x 2104<br>Zoom: 800%<br>Number of pixels: 8.416.000 |




### The physical marker/image
 

### Conclusion
