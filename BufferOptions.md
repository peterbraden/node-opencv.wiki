# BufferOptions
This is the object that has all the options for writing a matrix to a buffer.

***

***ext***
This is the format it should save to. 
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

###Example:

    image.toBuffer({
        ext: ".jpg",    //Be sure to include the . !
        jpegQuality: 95
    });
