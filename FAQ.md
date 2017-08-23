### Here are some frequently asked questions.

* Route or config not found after installation
  > Run `php artisan route:clear` and `php artisan config:clear`.

* About SVG files
  > SVG files cannot be cropped and resized, since this package relies on Intervention/image, which doesn't support SVG files.

* Image source not readable
  > Please enable `exif` extension.

* Missing translation
  > Please check the [customization document](http://unisharp.github.io/laravel-filemanager/customization#translations). Pull requests are appreciated!

* Can't upload large files
  > Modify `memory_limit` and `upload_max_filesize` directives in your `php.ini`.

* Method request() not work
  > Use [laravel-50 branch](https://github.com/UniSharp/laravel-filemanager/tree/laravel-50) of this package.

* Invalid upload request
  > Enable `exif` extension