### User space serial port

Userspace serial port is implemented in `/phantomuserland/phantom/dev/driver_isa_com.c` (untested)
with struct `com_port_t`.

It initializes with

 `phantom_device_t * driver_isa_com_probe( int port, int irq, int stage )`

It starts with `static int com_start(phantom_device_t *dev)`,
 
stops with `static int com_stop(phantom_device_t *dev)`

and input and output processes are performed with 

`static int com_read(struct phantom_device *dev, void *buf, int len)` and 

`static int com_write(struct phantom_device *dev, const void *buf, int len)`

While initialization process following parameters are set:

* port address (int port)


* port name


* IRQ-handler


* default baud rate - 9600


* configuration 8N1 (eight (8) data bits, no (N) parity bit, and one (1) stop bit)


There is a function allowing to change baud rate: 
`static void com_setbaud(struct phantom_device *dev, int speed)`, but it seems it does not work properly and for some reason kills debugging com output in qemu.

Userspace port can be detected with `static int com_detect(int unit, int addr)`.

### Kernel space serial port

In Phantom OS serial port is used for external logging. 

Serial port for debugging mode is implemented in `oldtree/kernel/phantom/ia32/debug_console.c` and is used by kernel

Everything that comes to console also redirects to **port 0x3F8** (COM1)

Port is initialized with function `arch_debug_console_init()`, and sets default parameters:


* default **baud rate** for debugging mode is 115200 and divisor is 1

 (divisor is 115200/baud rate and it is set to Divisor register of port to regulate baud rate)


* configuration **8N1** (eight (8) data bits, no (N) parity bit, and one (1) stop bit)


* IRQ-handler — disabled

There are no any functions to edit port parameters - the only way to change them is to change code

The output is performed in function `void debug_console_putc(int c)`