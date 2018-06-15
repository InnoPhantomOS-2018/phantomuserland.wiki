In Phantom OS serial port is used for external logging. 

It is implemented in _oldtree/kernel/phantom/ia32/debug_console.c_

Everything that comes to console also redirects to **port 0x3F8** (COM1)

Port is initialized with function **arch_debug_console_init()**, and sets default parameters:


* default **baud rate** for debugging mode is 115200 and divisor is (suddenly) 1 


* configuration **8N1** (eight (8) data bits, no (N) parity bit, and one (1) stop bit)


* IRQ-handler — disabled

There are no any functions to edit port parameters - the only way to change them is to change code

The output is performed in function void **debug_console_putc(int c)**