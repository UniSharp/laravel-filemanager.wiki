Here are some of the frequent asked questions, more complicated questions can be found in sidebar.

<br>

### Route or config not found after installation
Run `php artisan route:clear` and `php artisan config:clear`.

<br>

### Limitation of SVG files
SVG files cannot be cropped or resized.

<br>

### Image source not readable
Please enable `exif` PHP extension.

<br>

### Missing translation
Please check the [customization document](http://unisharp.github.io/laravel-filemanager/customization#translations). Pull requests are appreciated!

<br>

### Can't upload large files
Modify `memory_limit` and `upload_max_filesize` directives in your `php.ini`.
If you see the exact error message "File size exceeds server limit (2M)", this is usually related to php.ini configuration. The `2M` is the default value for post_max_size and upload_max_filesize.

To debug if php.ini is set properly, you can use the following line somewhere in your view or controller:
```
dd(ini_get('post_max_size'), ini_get('upload_max_filesize'));
```
If both values are `2M`, please check if php.ini configuration is in the right place.

<br>

### Method request() not work
Use [laravel-50 branch](https://github.com/UniSharp/laravel-filemanager/tree/laravel-50) of this package.

<br>

### Invalid upload request
Enable `exif` PHP extension