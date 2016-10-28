# How it works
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