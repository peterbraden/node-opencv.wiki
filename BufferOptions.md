# BufferOptions
This is the (optional) object that has all the options for writing a matrix to a buffer.
Recognised options are 'ext', 'jpgQuality' and 'pngCompression'.

***

***ext***
This is the format it should save to. default '.jpg'
Supported formats are:
* .bmp
* .dib
* .jpeg*
* .jpg*
* .jpe*
* .jp2*
* .png*
* .pbm
* .pgm
* .ppm
* .sr
* .ras
* .tiff*
* .tif*

The formats with a * are not always available, for more information, see the OpenCV docs:

[http://docs.opencv.org/modules/highgui/doc/reading_and_writing_images_and_video.html#Mat%20imread%28const%20string&%20filename,%20int%20flags%29](http://docs.opencv.org/modules/highgui/doc/reading_and_writing_images_and_video.html#Mat%20imread%28const%20string&%20filename,%20int%20flags%29)

***

***jpegQuality***

The quality of the JPEG image after compression. Can be anywhere from 0 to 100, the default is 95.

***

***pngCompression***

The amount of compression for a PNG, it goes from 0 to 9. The default is 3.
 
***




###Examples:

`// default synchronous convert to .jpg @ quality 95  `
`var buff = image.toBuffer();  `
  
`// synchronous convert to .jpg @ quality 75  `
`var buff = image.toBuffer({  `
        `ext: ".jpg",    //Be sure to include the . !  `
        `jpegQuality: 75  `
    `});  `
  
`// default asynchronous convert to .jpg @ quality 95  `
`image.toBufferAsync( function(err, buff){ /* do something with buff */ } ); // note: err currently always null  `
  
`// asynchronous convert to .png @ compression 4  `
`image.toBufferAsync(  `
    `function(err, buff){ /* do something with buff */ }, // note: err currently always null  `
    `{  `
        `ext: ".png",    //Be sure to include the . !  `
        `pngCompression: 4  `
    `}  `
`);  `
  
