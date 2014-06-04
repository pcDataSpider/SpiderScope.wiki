# Configuration

The SpiderScope is configurable through the file "config.txt" in the installation directory. If this file does not exist, all default options are used. Each option should be on its own line, in the form
`OPTIONNAME=VALUE`

`VALUE` can represent a string, number, or boolean. Boolean values are either "True" or "False". The configuration file is case insensitive. Lines beginning with # or ; are ignored and can be used for comments. Leading whitespace is removed.

## Configuration Options
|Option Name|Default Value|Description|
|---|---|---|
| plugin_dir| plugins| Directory to look for plugins|
| progress_precision| 25| Precision of progressbars. Determines how many steps the progress bar takes before completion.|
| file| log.txt| which file to log to|
| console| False| log to the console|
| log_sync| False| log information about sync packets|
| log_points| False| log every data point|
| log_stream| False| log every stream packet|
| log_control| False| log every control packet|
| log_msg| True| log all messages back and forth. (not streams)|
| log_buffer| False| log the entire buffer anytime there is at least one packet|
| log_parsing| False| log the parsing process|
| log_bad_checksum| False| log all bad checksums (does not work if ignore_checksum is True)|
| debug_points| False| add debug information about points (for graph tools/recordings)|
| debug_dialog| False| Show dialog on debug packet|
| baud| 115200|baud rate|
| timeout| .5| timeout for initial port communication test|
| ignore_checksum| False| Ignore bad checksums|
| buffer_size| 500| buffer size for each channel|