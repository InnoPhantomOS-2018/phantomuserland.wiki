## Logging system

Logging and printing are implemented with  macros `SHOW_ERROR/SHOW_INFO/SHOW_FLOW` and `LOG_ERROR/LOG_INFO/LOG_FLOW` defined in `/phantomuserland/include/debug_ext.h`
 using functions 
* `void lprintf(char const *fmt, …)`

    (is placed in `/phantomuserland/phantom/libkern/lprintf.c`, used for logging, prints directly into debug console)
* `int kvprintf(const char *fmt, void (*func)(int, void*), void *arg, int radix, va_list ap)`

    (is placed in `/phantomuserland/phantom/libc/subr_prf.c`, general print formatter)

There are three types of messages:
* flow: used to trace execution
* info: tells things that are important but not an error
* error: used if something has gone wrong

To make output more understandable and structured following properties are used:
* errors are printed with "\x1b[31m" (RED) color;
* info is printed with "\x1b[33m" (YELLOW) color;
* flow is printed with "\x1b[32" (GREEN)  color;
* "\x1b[0m"  color is used by default.

## Debugging level

The severity of message can be set - the smaller severity is, the more serious is message.
To specify the module that created the message you have to define a string called
`DEBUG_MSG_PREFIX`.


The maximum severity level is dynamically specified by by defining the following variables/macros:
* `debug_level_flow`
* `debug_level_info`
* `debug_level_error`

 Maximum seriousness level is specified by defining
*  `DEBUG_MAX_LEVEL_FLOW`
*   `DEBUG_MAX_LEVEL_INFO`
*   `DEBUG_MAX_LEVEL_ERRROR`

 Execution can be delayed after each printed message by defining the duration (in ms) via:
 * `DEBUG_WAIT_ON_MSG` (for flow and info)
 * `DEBUG_WAIT_ON_ERROR` (for error)

