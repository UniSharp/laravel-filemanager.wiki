Summary of [#592](https://github.com/UniSharp/laravel-filemanager/issues/592): 

* If web server is `NginX`, adjust `client_max_body_size`.
* If web server is `Apache`, adjust `upload_max_filesize` and `post_max_size`.

### Notice
`memory_limit` config in `config/lfm.php` should also be adjusted to a larger value, since there are some [memory issues](https://github.com/Intervention/image/issues/781).