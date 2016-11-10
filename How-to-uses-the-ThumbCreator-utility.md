`ThumbCreator` is an utility to create thumbnails.

***

- [Basic operation](#basic-operation)
  * [Instantiate the class](#instantiate-the-class)
  * [Call methods](#call-methods)
  * [Save the thumbnail](#save-the-thumbnail)
- [Methods](#methods)
  * [`crop()`](#-crop---)
    + [Parameters for `crop()`](#parameters-for--crop---)
  * [`fit()`](#-fit---)
    + [Parameters for `fit()`](#parameters-for--fit---)
  * [`resize()`](#-resize---)
    + [Parameters for `resize()`](#parameters-for--resize---)
- [Save the thumbnail](#save-the-thumbnail-1)
  * [`save()`](#-save---)
    + [Parameters for `save()`](#parameters-for--save---)

# Basic operation
To create a thumbnail, you have to follow three steps.

## Instantiate the class
Instantiate the class, passing the path of a file as a parameter to the constructor.  
Example:

        $thumber = new ThumbCreator('400x400.gif');

The path can be:

* a relative path (to `APP/webroot/img`);
* a relative path using [plugin syntax](http://book.cakephp.org/3.0/en/appendices/glossary.html#term-plugin-syntax);
* a full path;
* a remote url.

## Call methods
Call one (or more) methods that alter the original image.  
Example:

        $thumber = new ThumbCreator('400x400.gif');
        $thumber->resize(200);

See the [methods list](https://github.com/mirko-pagliai/cakephp-thumber/wiki/How-to-uses-the-ThumbCreator-utility#methods) below.

## Save the thumbnail
Save the thumbnail, calling the `save()` method.  
Example:

        $thumber = new ThumbCreator('400x400.gif');
        $thumber->resize(200);
        $thumb = $thumber->save();

Note that the `save()` method returns the path of the thumbnail.  
See [how to use the `save()` method](https://github.com/mirko-pagliai/cakephp-thumber/wiki/How-to-uses-the-ThumbCreator-utility#save-the-thumbnail-1) below.

# Methods
You can call one (or more) methods that alter the original image.

## `crop()`
    crop(int $width = null, int $heigth = null, array $options = [])

It crops the image, cutting out a rectangular part of the image.  
You can define optional coordinates to move the top-left corner of the cutout to a certain position.

### Parameters for `crop()`
**int $width**  
Required width

**int $width**  
Required heigth

**array $options**
Options for the thumbnail. You can use:  
* `x` (`int`, x-coordinate of the top-left corner if the rectangular cutout. By default the rectangular part will be centered on the current image);
* `y` (`int`, y-coordinate of the top-left corner if the rectangular cutout. By default the rectangular part will be centered on the current image).

## `fit()`
    fit(int $width = null, int $heigth = null, array $options = [])

It resizes the image, combining cropping and resizing to format image in a smart way. It will find the best fitting aspect ratio on the current image automatically, cut it out and resize it to the given dimension.

### Parameters for `fit()`
**int $width**  
Required width

**int $width**  
Required heigth

**array $options**. You can use:  
* `upsize` (`bool`, keep image from being upsized, default `true`);
* `position` (`string`, position where cutout will be positioned. By default the best fitting aspect ration is centered. For possibile values, see [here](http://image.intervention.io/api/fit)).

## `resize()`
    resize(int $width = null, int $heigth = null, array $options = [])

It resizes the image.

### Parameters for `resize()`
**int $width**  
Required width

**int $width**  
Required heigth

**array $options**. You can use:  
* `aspectRatio` (`bool`, constraint the current aspect-ratio if the image, default `true`);
* `upsize` (`bool`, keep image from being upsized, default `true`).

# Save the thumbnail
## `save()`
    save(array $options = [])

Saves the thumbnail and returns its path.

### Parameters for `save()`
**array $options**. You can use:  
* `format` (`string`, thumbnail format. Valid values: `bmp`, `gif`, `ico`, `jpg`, `png`, `psd`, `tiff`. By default, it uses the same format of the original image);
* `quality` (`int`, define optionally the quality of the image, from 0 (poor quality, small file) to 100 (best quality, big file). Quality is only for the `jpg` format. The default value is 90);
* `target` (`string`, custom full path target for the thumbnail. By default, the path is automatically set).