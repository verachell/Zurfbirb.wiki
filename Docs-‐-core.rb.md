Note that some methods in core.rb are designed primarily for the user to call. Other methods are less likely to be called by users, designed primarily for the Zurfbirb core. 

All methods will be listed here: the user-oriented methods are in the top section and the Zurfbirb-oriented methods in the bottom section. Of course, the user may call any of the methods.

## in_file

`in_file(filename, dirname_from_root: $dir_lookup_arr, use_working_dir: true)`

Given a filename and optional dir name, returns a string containing its contents. The directories are examined in the order specified in `dirname_from_root`, which defaults to the pre-defined `$dir_lookup_arr`. For typical use case you can leave it to the default setting.

Example usage: `mystring = in_file("sometext.txt")`

Note that `use_working_dir` refers to the directory from which the ruby process was run - this is not the same as the directory relative to the file calling this method. For the typical use case you can leave use_working_dir to the default setting of true.


***
## req_all_in_dir
`req_all_in_dir(dir_from_root)`

 require_relative everything in the directory specified in the argument.
 if the dir does not exist or is empty or contains files not ending in .rb, that is OK
 files not ending in .rb won't be loaded
 Returns true if directory exists and is not empty. A true return value does not
 automatically mean files were loaded - files may have all ended
 with something other than .rb.
 False is returned if directory does not exist or is empty


NEXT - finish req_all_in_dir. Then keep going, adding each method in core.rb to either the top or bottom section.