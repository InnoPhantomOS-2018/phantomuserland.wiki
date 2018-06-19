# Kernel Parameters Parsing

Command line parser is placed in `phantomuserland/oldtree/kernel/phantom/boot_cmd_line.c`.

Kernel startup args are:
* `-d=max_error_level (0-255)` - regulates error level
* `-e=max_error_level (0-255)` - regulates error level
* `-i=max_info_level (0-255)` - regulates level of information
* `-f=max_flow_level (0-255)` - regulates flow level
* `-s=syslog_dest_ip_addr` - sets syslog destination

* `--pause` - enables pause on pressEnter func call - for early kernel startup debug
* `--novesa` - skip BIOS (realmode interrupt) VESA init, used to test native graphics drivers
* `--nocom` - regulates usage of debug console
* `--unattended` - allows to skip panic situations

Multiboot command line (input of `void phantom_parse_cmd_line( const char* cmdline )`) looks like:

`kernel_name [<booting-options and foo=bar> --] <args to main>`

(if `kernel_name` is empty then default name 'phantom' is used)


After parsing 
* `boot_argv` will contain `booting-options`
* `main_argv` will contain `args to main`
* `main_env` will contain `foo=bar`

All these arguments go to `main()`, but `main_argv` is never used.


Default arguments are static const char `*default_argv[] = {"phantom", 0}` and `static const char *default_env[] = {0}`.
Arguments often are rewritten in code.