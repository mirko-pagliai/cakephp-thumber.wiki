# Basic operation
You have to follow three steps:

1. instantiate the class, passing the path of a file as a parameter to the constructor.  
The path can be a relative path (to `APP/webroot/img`), a full path or a remote url.  
Example:

        $thumber = new ThumbCreator('400x400.gif');

2. call one (or more) methods that alter the original image.  
Example:

        $thumber = new ThumbCreator('400x400.gif');
        $thumber->resize(200);

3. save the thumbnail, calling the `save()` method.  
Example:

        $thumber = new ThumbCreator('400x400.gif');
        $thumber->resize(200);
        $thumb = $thumber->save();

Note that the `save()` method returns the path of the thumbnail.

## Methods
You can call one (or more) methods that alter the original image.

## crop()
    crop(int $width = null, int $heigth = null, array $options = [])

### Parameters
**int $width**  
Required width

**int $width**  
Required heigth

**array $options**
Options for the thumbnail. You can use:
* `x` (`int`, x-coordinate of the top-left corner if the rectangular cutout. By default the rectangular part will be centered on the current image);
* `y` (`int`, y-coordinate of the top-left corner if the rectangular cutout. By default the rectangular part will be centered on the current image).