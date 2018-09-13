    private function proceedSingleUpload($file)
    {
        $new_filename = $this->getNewName($file);
        $new_file_path = parent::getCurrentPath($new_filename);

        event(new ImageIsUploading($new_file_path));
        try {
            if (parent::fileIsImage($file) && !in_array($file->getMimeType(), ['image/gif', 'image/svg+xml'])) {
                // Handle image rotation
                Image::make($file->getRealPath())
                    ->orientate() //Apply orientation from exif data
                    ->resize(840, 560)->insert('assets/watermark.png','bottom-left',10,10)->save($new_file_path);

                // Generate a thumbnail
                if (parent::imageShouldHaveThumb($file)) {
                    $this->makeThumb($new_filename);
                }
            } else {
                // Create (move) the file
                File::move($file->getRealPath(), $new_file_path);
            }
            if (config('lfm.should_change_file_mode', true)) {
                chmod($new_file_path, config('lfm.create_file_mode', 0644));
            }
        } catch (\Exception $e) {
            array_push($this->errors, parent::error('invalid'));

            Log::error($e->getMessage(), [
                'file' => $e->getFile(),
                'line' => $e->getLine(),
                'trace' => $e->getTraceAsString()
            ]);

            return false;
        }

        // TODO should be "FileWasUploaded"
        event(new ImageWasUploaded(realpath($new_file_path)));

        return $new_filename;
    }