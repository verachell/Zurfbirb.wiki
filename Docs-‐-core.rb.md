Note that some methods in core.rb are designed primarily for the user to call, while others are primarily for the Zurfbirb core. All will be listed here, 

## in_file

`in_file(filename, dirname_from_root: $dir_lookup_arr, use_working_dir: true)`

Given a filename and optional dir name, returns a string containing its contents. 

Example usage: `mystring = in_file("sometext.txt")`

Note that `use_working_dir` refers to the directory from which the ruby process was run - this is not the same as the directory relative to the file calling this method. For the typical use case you can leave use_working_dir to the default setting of true.


***

 require_relative everything in the directory specified in the argument.
 if the dir does not exist or is empty or contains files not ending in .rb, that is OK
 files not ending in .rb won't be loaded
 Returns true if directory exists and is not empty. A true return value does not
 automatically mean files were loaded - files may have all ended
 with something other than .rb.
 False is returned if directory does not exist or is empty