If you try to upload a student / user photo without success, here are some tips to help you:

* Verify the _/assets/StudentPhotos/_, _/assets/UserPhotos/_, and _/assets/PortalNoteFiles/_ folders are writable. The Apache user (usually _www-data_) should have the permission to write into these folders.
	
* Maybe the file you try to upload is too large: the size of the photos is limited to 2Mb (value hardcoded in the _modules/Students/Student.php_ & _modules/Users/User.php_ files); also check the _post_max_size_ & _upload_max_filesize_ config values in your _php.ini_ file.