# Contents:
- [Execution process](#execution-process)
- [Quick folder reference](#quick-folder-reference)
- [Notes](#notes)

## Execution process
Case for ia32, since it seems to be the most complete (Intel, x386)
### **entry.S** (architecture-dependent)
(/oldtree/kernel/phantom/ia32/entry.S)\
Exists for ARM, ia32, e2k(Эльбрус/Elbrus) and MIPS.\
Most code is skipped and is there for multiboot/multiboot2 - it sets up the variables and magic numbers in the header for the multiboot, sets the basic videomode up, then gets the variable for multiboot2 magic cookie.\
Boot code sets up the stack, resets the flags and BSS, then pushes the parameters onto the stack and runs phantom_multiboot_main.\
Also contains some special PM [VESA code](#boots-vesa-code).\
The protected mode is set up by grub itself.

### phantom_multiboot_main
(phantomuserland/oldtree/kernel/phantom/multiboot.c):
(IA32 only) Gets the multiboot parameters and passes the parameters to the kernel symbol table (phantomuserland/phantom/libphantom/symtab.c).
1. Tries to check the cookie and goes into an infinite loop if the cookie doesn’t belong to Multiboot2
2. **arch_init_early()** - sets up the basic architecture-dependent things, such as hardware ports and buses. No interrupts or anything else yet
3. **board_init_early()** - hardware-dependent early initialization (ex. Raspberry PI board requires it’s trap table to exist at address 0)
4. **board_init_cpu_management()** - initializes everything needed for cpu management on a particular hardware
    1. **phantom_init_descriptors()** - initializes segment descriptors.
    2. **phantom_fill_idt()** - create an Interrupt Descriptor Table
    3. **phantom_load_idt()** - load the dispatch table pointer into the CPU itself
5. **board_init_interrupts()** - sets up (and, for most boards, disables) the interrupts
    1. **phantom_pic_init()** - initializes the Programmable Interrupt Controller, sets up the ICW (Initialization Command Words), and OCW (Operation Control Words)
    2. **arch_debug_console_init()** - architecture dependent debug output initialization (IA32 - COM-port output)
6. **arch_float_init()** - architecture-dependent initialization of the floating-point cpu unit
7. **phantom_heap_init()** - heap initialization.
8. **amap_init()** - initializes the memory allocator.
9. If ARCH_ia32:\
    **make_mem_map()** - maps the memory for specific things, such as high RAM (kernel), low RAM(userspace), as well as command-line parameters, external UNIX modules and ELF headers.\
    Else:\
    **board_fill_memory_map(&ram_map)** - mostly hardcoded initialization procedures utilizing some semi-obscure hardware-based gimmicks, such as hardcoding a certain amount of RAM/video memory and trying to get the amount of memory by creating an uninitialized variable.
10. **SET_MEM(kvtophys(_start_of_kernel), end-_start_of_kernel, MEM_MAP_KERNEL)** - marks the memory taken up by the kernel as kernel memory.
11. **hal_init_physmem_alloc()** - allocates 2 Hardware Abstraction Layer memory arenas, fills them and fills their structs, and then changes the structures to mark them as empty (internal function marks the arenas as filled)
12. **amap_iterate_all( &ram_map, process_mem_region, 0 )** - calls process_mem_region on all entries of the memory map\
    **process_mem_region()** - a function with many magic numbers, such as page sizes etc., to register high and low RAM with the HAL.
13. **hal_sti()** - enables HAL interrupts.
14. **__phantom_run_constructors()** - runs other initialization routines, provided by the linker.
15. If ARCH_ia32:\
    **phantom_parse_cmd_line()** - parse command line parameters, if any   
16. **detect_cpu(0)** - tries to get the information about the CPU 0.
17. **identify_hypervisor()** - identify the hypervisor the system is running on.
19. **main()** - run the system main function.

### main
(phantomuserland/oldtree/kernel/phantom/main.c):
1. **run_init_functions( INIT_LEVEL_PREPARE )** - runs early initialization functions. Uses INIT_ME macro for registering initialization functions.
2. **init_irq_allocator()** - initializes an arena for interrupts.
3. **phantom_paging_init()**  - initializes the paging by initializing the pagetables.\
    Uses **phantom_map_mem_equally()** - sets the memory as RO for important memory pages, such as kernel, while setting other pages as RW.
4. **board_init_kernel_timer()** - initializes the CPU clock 0 at 100 Hz and sets an interrupt handler for the clock.
5. **phantom_timed_call_init()** - initializes the queue for timed calls.
6. **hal_init()** - allocates and initializes a heap for HAL and Phantom VM. Has 2 versions, for Windows OS and seemingly for VMs, potentially Phantom VM. “VM” version uses hal_init_vm_map(), which allocates and initializes a part of a memory then either marks them as  free, or marks a part of the newly allocated memory as free.
    1. **pvm_alloc_init()** - allocates an arena for Phantom Virtual Machine objects, for some reason. Should be moved further, closer to actual PVM initialization?
7. **arch_threads_init()** - sets up the threads on a specific architecture.
8. **phantom_threads_init()** - initializes the thread, conditional locks, mutexes and semaphor queues. Semaphor initialization is based on a preprocessor definition CONF_NEW_SEMA_FUNC, which is a flag for using newer, handle-based semaphores, the presence of which also forces the system to allocate a semaphor pool. **Starts a new thread, the “idlest” thread, in an extreme case there are absolutely no threads to run.**
    1. If NEW_SNAP_SYNC:\
    **phantom_thread_init_snapper_interlock()** - only used if a macro to enable newer snapshot synchronization is enabled.
    2. **threads_inited = 1** - logically supposed to go later, but it is required by phantom_import_main_thread().
    3. **phantom_import_main_thread()** - initializes the main thread. This main thread is the initial thread of execution simply registered in the system.
        1. **common_thread_init()** - seems to be somewhat unfinished/rushed. Fills the things for a thread structure.
9. **heap_init_mutex()** - initializes a mutex for the heap
10. **pvm_alloc_threaded_init()** - creates an object allocator mutex for PVM. Shouldn’t it be later, close to other PVM initializations?
11. If Not DRIVE_SCHED_FROM_RTC - realtime clock\
    **phantom_request_timed_call( &sched_timer, TIMEDCALL_FLAG_PERIODIC )**
12. **hal_set_softirq_handler( SOFT_IRQ_THREADS, (void *)phantom_scheduler_soft_interrupt, 0 )**\
    Both functions will set the scheduling function to run periodically.
13. **net_timer_init()** - initializes the net timer. **Spawns a thread to process net events.**
14. **phantom_init_part_pool()** - initializes the partition pool.
15. **phantom_find_drivers( 0 )** - first pass of driver initialization, only interrupts are available:\
    _Stage 0_:
    1. If HAVE_PCI:\
    **loadpci()** - Checks the whole world (255 * 32 checks) to find PCI devices.
    2. **board_make_driver_map()** - register the hardware-dependent drivers from the board.\
    _Stage 3_:
    3. Adds a debug command to the kernel debugger. to list the device drivers.\
    _All stages_:
    4. Tries to probe MAXPCI device ports to find which ones are used.
    5. Then tries the same with VirtIO devices. VirtIO devices are also considered to be PCI devices. 
    6. **probe_isa()** - probes for ISA bus.
    7. Then probes the board-dependent drivers.
    8. **probe_etc()** - probes for other drivers, such as console, framebuffer and SMBIOS.
16. **board_start_smp()** - starts the multiprocessing. On most boards simply calls **phantom_init_apic()**.\
    **phantom_init_apic()** - initializes the Advanced Programmable Interrupt Controller.
17. **dpc_init()** - initializes the Deferred Procedure Call thread.
18. **phantom_process_boot_options()** - processes the command-line boot options from before (phantom_parse_cmd_line). Processes the options regarding debug levels.
19. **dbg_init()** - external function for initializing the unused kernel debugger.
20. **hal_init_physmem_alloc_thread()** - **starts a thread for replenishing the reserves of physical memory.**
21. **port_init()** - initializes the network ports, optionally creating an arena for the ports of hardcoded size (512).
22. net_stack_init() - initializes the network stack:
    1. **cbuf_init()** - initializes 2 lists of circular buffers - blocking and nonblocking, with 10 buffers in nonblocking list.
    2. **if_init()** - creates a hash table for network interfaces along with a mutex.
    3. **ethernet_init()** - does nothing. Most likely not doing anything due to drivers being loaded somewhere else.
    4. **arp_init()** - initializes the ARP.
    5. **ipv4_init()** - initializes the IPv4 protocol.
    6. **loopback_init()** - registers the 127.0.0.1 address as a loopback interface.
    7. **udp_init()** - initializes a hashtable of 256 elements for UDP.
    8. **tcp_init()** - initializes a hashtable of 256 elements for TCP.
    9. **resolver_init()** - IP resolver initialization. Comments state that the implementation is very basic with a dumb simple cache.
    10. **phantom_trfs_init()** - initialization of the Trivial Remote File System client. **Starts 2 threads** and initializes a message queue.
    11. **start_tcp_echo_service()** - **starts 2 threads: for TCP echo packets and, obviously, for UDP echo packets**.
23. **phantom_find_drivers( 1 )** - see **phantom_find_drivers()** above.
24. **run_init_functions( INIT_LEVEL_INIT )** - see **run_init_functions()** above.
25.For IA32:\
For VESA support:\
**phantom_init_vm86()** - initializes the virtual 8086 emulation. Needed solely for VESA.
    1. **phantom_load_gdt()** - re-loads the global descriptor table and also activates the local descriptor table.
    2. **phantom_load_main_tss()** - reloads TSS.
    3. Memory for the emulation is allocated in the lower RAM.
    4. The Task State Segment flags and addresses are set.
    5. The VM86 flags and addresses are set.
26.For IA32:\
For VESA support:\
**phantom_init_vesa()** - initializes the VESA subsystems.
    1. **getVesaControllerInfo()** - gets the controller info, sets up the VM86 TSS memory and stores the data
        1. **phantom_bios_int_10()** - calls the 17th interrupt, for video services. 
    2. **getVesaEdid()** - gets the Extended Display Identification Data. Simply calls phantom_bios_int_10() with different arguments.
    3. **getVesaModeInfo()** - get the information about a given video mode from VESA BIOS extensions.
    4. **set_video_driver_bios_vesa_pa()** - allocates memory for the video mode data.
    5. **set_video_driver_bios_vesa_mode()** - sets the video mode, also enforces the frame buffer to be linear. This is needed for the special “VESA” driver.
    6. If VESA_ENFORCED:\
    **setVesaMode()** - sets the VESA video mode. Needed for the special "VESA" driver.
    7. If VESA_ENFORCED:\
    **video_drv_basic_vga_set_text_mode()** - switches to VGA text mode in case of failure to enforce VESA.
    8. **phantom_enforce_video_driver()** - tries to force the hardware to use the given video mode.
27. **phantom_start_video_driver()** - tries to find and start a suitable video driver.
    1. **phantom_select_video_driver()** - scans for video drivers and selects the best based on the maximum available resolution. If VESA_ENFORCED, then a special hacky “VESA” driver is chosen.
    2. **video_post_start()** - initializes the z-buffer, window system locks and the cursor.
        1. **select_accel_driver()** - in case of VESA enforcement, tries to get any accelerated driver.
        2. **phantom_init_console_window()** - tries to create the console window, the debug window regarding the threads and a “launcher” window. Feels a bit out of place here.
28. **init_main_event_q()** - initializes multiple event queues, such as UI event queue, keypress event queue etc. Contains an “ev_unused_events” as a pool for un-filled events.
29. **phantom_find_drivers( 2 )** - see phantom_find_drivers() above.
30. If HAVE_UNIX:\
**phantom_unix_fs_init()** - initializes the UNIX filesystem. Associates some unix directory names with Phantom objects.
31. If HAVE_UNIX:\
**phantom_unix_proc_init()** - initializes UNIX process system.
32. If HAVE_UNIX:\
If ARCH_IA32(in the function itself):\
**phantom_start_boot_modules()** - tries to start UNIX modules passed to the bootloader. Modules need to start with “PMOD_”.
33. usb_setup() - searches for USB ports, initializes their controllers (UHCI or OHCI) and starts a thread to listen to usb events.
34. Then, a number of tests run based on command line arguments, specifically the first 3, “-test [test number] [test argument]”, but only for non-ARM architectures. For ARM, all tests are run regardless.
35. If IA32:
**connect_ide_io()** - tries to connect 2 ATA devices. This is related to incompatibility of Phantom memory structure and ATA design. ATA contains a controller and 2 disks, but Phantom wants to use the 2 disks without the controller.
    1. **setup_simple_ide()** - setup the ATA bus ports and memory addresses. Searches for 2 devices with a unique vendor. The vendor and device IDs are hardcoded.
        1. **phantom_pci_find()** - scans all ports to find a specific PCI device from a specific vendor. Only used here.
        2. **phantom_pci_find_class()** - scans all ports to find a PCI device of a specific class and a specific subclass. Also only used here.
        3. **pio_set_iobase_addr()** - sets the register addresses based on 3 base addresses.
        4. **int_enable_irq()** - enables interrupt mode for ATA buses.
        5. **dma_pci_config()** - setups the I/O Direct Memory Access for ATA. Needed before any calls to ATA are done.
        6. **reg_config()** - undocumented ATA step, determines the number and type of drives attached.
    2. **simple_ide_idenify_device()** - tries to identify the type of ATA devices, such as ATA/ATAPI/CFATA
        1. **reg_pio_data_in_lba28()** - Easy way to execute a PIO Data In command using an LBA sector address.
            1. **exec_pio_data_in_cmd()** - Execute a Programmable I/O Data In command
        2. **parse_i_disk_ata()** - tries to parse info about a particular disk.
        3. **dump_i_disk()** - prints out information from a disk info structure.
    3. The biggest number of sectors from the 2 devices is taken. For some reason, the variable is called “both_size”, even though it’s the size of just 1 device. Called an “insane hack” by the creator due to incompatibility of phantom memory structure and ATA design (see above).
    4. **phantom_create_disk_partition_struct()** - fills a structure with data about disk partition. In this case fills the structure for “both” variable.
    5. **make_unit_part()** - fills the structure for one of the devices.
36. **start_phantom()**:
    1. If not NEW_SNAP_SYNC:\
    **phantom_snap_threads_interlock_init()** - tries to initialize conditions for entering vm, exiting vm, snapshots and sleeping and a mutex for “ILck”.
    2. If not PAGING_PARTITION:\
    **init_paging_device()** - Initializes the paging condition and paging mutex.
        1. **dpc_request_init()** - initializes a DPC request and puts it to the beginning of the DPC system. Also can start the interrupts.
        2. Starts a thread, **paging_device_io_thread**.
    3. If not PAGING_PARTITION:\
    **pager_init()** - sets up the I/O pointers, initializes 2 mutexes, sets up the structures for freelist and superblock I/O, gets the superblock, checks the disk and updates the superblock.
        1. **pager_get_superblock()** - searches for 2 superblocks from 2 different disks, tries to fix the free-list block, checks the disk for errors.
        2. **pager_fast_fsck()** - checks to see if fsck is needed.
        3.pager_update_superblock() - flushes the superblock buffer.
    4. If PAGING_PARTITION:\
    **partition_pager_init()** - gets the superblock, performs fast check and updates the superblock.
    5. **vm_map_init( N_OBJMEM_PAGES+1 )** - Initializes a map for virtual memory, fills its pages, then tries to load a pager pagelist. If it doesn’t exist, then it creates one. **Starts 3 threads and a trap handler for IA32.**
37. If ARCH_IA32:\
**phantom_check_disk_check_virtmem()** - does nothing right now, the whole code is #if 0-ed. Judging by the commented-out and definitely outdated code, the function simply compares physical and virtual memory blocks of 4096 bytes, notifying of any errors.
38. **load_classes_module()** - loads the initial classes needed for phantom VM.
    1. If ARCH_ia32:\
    **phantom_multiboot_find()** - tries to find a multiboot module with the given name from multiboot parameters from grub.cfg. In this case, it’s “classes”.
    2. **pvm_bulk_init()** - bulk class saver/loader initialization for the system to get initial classes with. Simply sets 2 function pointers for reading and seeking.
39. **phantom_find_drivers( 3 )** - see **phantom_find_drivers()** above.
40. If HAVE_NET:\
Network initialization flag is set.
41. **pvm_root_init()** - sets up the phantom virtual machine. Allocates a heap consisting of a number of arenas, with the number defined by ARENAS macro, then creates some root objects. Also adds all environment variables from booting to the Phantom Virtual Machine:
    1. **set_root_from_table()** - sets the roots for Phantom Virtual Machine classes. Very hardcoded.
    2. pvm_boot() - gets, creates and executes an object of the boot class.
42. **activate_all_threads()** - starts all registered PVM threads. Should probably be renamed to follow the naming pattern for PVM functions, like pvm_activate_all_threads?
43. **vm_enable_regular_snaps()** - sets the flag to enable regular snapshots.
44. **phantom_find_drivers( 4 )** - see **phantom_find_drivers()** above.
45. **run_init_functions( INIT_LEVEL_LATE )** - see **run_init_functions()** above.
46. Then the system simply sleeps for 20000 msec in an infinite loop.
47. **phantom_shutdown()** - checks if the function have been re-entered, tries to shut down all CPUs except for the CPU used to boot, stops all threads by issuing a stop and a snapshot request, stops the dpct:
    1. **run_stop_functions( STOP_LEVEL_EARLY )** - tries to call run_next_stop, which is copy-pasted from run_next_init, down to level names and calling the init functions, not the stop functions. Most likely broken due to this. 
    2. **phantom_check_disk_save_virtmem()** - there are 2 versions of this function, both in sensible locations, most likely the version used is in oldtree/kernel/phantom/ide_io.c, since the other version in oldtree/kernel/phantom/paging_device.c seems to require prompts. The likely version does nothing, the paging version tries to write the virtual memory to disk 0.
    3. **vm_map_finish()** - stops lazy pageouts.
    4. **vm_map_wait_for_finish()** - waits for a snapshot to occur.
    5. **run_stop_functions( STOP_LEVEL_PREPARE )**
    6. **run_stop_functions( STOP_LEVEL_STOP )**\
        See run_stop_functions() above.
    7. **pager_finish()** - flushes the free list, marks the pager as clean and updates the disk’s superblock.
    8. **acpi_reboot()** - called if the SHUTDOWN_FLAG_REBOOT is set, tries to reboot the Advanced Configuration and Power Interface.
    9. **acpi_powerdown()** - called if SHUTDOWN_FLAG_REBOOT is not set. Prepares and sends the ACPI to sleep.
    10. **ia32_intel_poweroff() - bad ugly hack to try to shutdown the computer if the previous calls failed. Will break on everything if the ARCH_ia32 is removed, since the definition and the implementation don’t exist without it but the call does.**
    11. **hal_cpu_reset_real()** - tries to shutdown the CPU.


## Quick folder reference
* apps - unused folder with tetris written in Phantom intended for different applications
* build - compiled tools written in java
* doc - some descriptions on phantom language, TODOs, info on KolibriOS compatibility, some articles
* etc - “Mostly junk.” according to the readme. Experimental code, old code, minor files, such as syntax highlight rules.
* include - header files
* oldtree - The implementation for kernel functions and some tests. The headers are stored in "/include" and "/phantom". The tests in this folder are assumed to be older
* phantom - most of the OS code
* plc - outdated phantom language compiler
* plib - phantom user-mode library
* run - tools needed to run the system
* test - folder with new test cases
* tools - different tools, such as filesystem-checking tools, Phantom compiler, etc


## Notes
### Technical notes/comments
**mboot.S** - An unfinished code to jumpstart processors other than the booting processor, needed for SMP.\
"/oldtree" - this folder exists due to some unknown old error preventing the OS from being compiled if the files are moved from this folder. The issue is most likely resolved, but the Makefiles need to be changed.\
IA32 is essentially the same to i386 and actually uses all the same code as i386 by including it.

#### phantom_mutliboot_main
**phantom_multiboot_main()** - The infinite loop should probably be fixed somewhere. entry.S contains headers for both multiboot and multiboot2, yet it can’t run with multiboot2.

**board_init_cpu_management()** - the interntal functions are platform-dependent, despite the naming. Should be renamed.

**phantom_heap_init()** - The comments and the code are a bit strange. First, a non-existent function “vm_init” is referenced in the comments. Then, the comments say that the heap is supposed to be already mapped - this means MMU mapping, which is supposed to have happened somewhere beforehand. Not sure where that happens, exactly. The actual function consists of 3 lines of setting up the variables and calling the helper function. Maybe move the helper function into the main function.

**SET_MEM(kvtophys(_start_of_kernel), end-_start_of_kernel, MEM_MAP_KERNEL)** - Potentially needed for debugging, according to the creator, might not have any real physical meaning.

**detect_cpu(0)** - Some values appear to be hardcoded, like vendor info, not sure if it is possible to change that. Also, I haven’t seen any other code yet that deals with other cores/CPUs, so potential inefficiency? Might be completely unused, according to the creator. Previous versions seem to use identify_cpu(), which looks like it’s the same as detect_cpu(), but outdated. Still exists in the code, so it’s worth noting, I think.

**identify_hypervisor()** - VERY hardcoded, could be improved. Also, not quite sure why this code is architecture dependent. Only the retrieval is arch dependent, the identification could be made universal. Probably unused.

#### main
**run_init_functions( INIT_LEVEL_PREPARE )** - Uses a somewhat ugly run_next_init, which is just a switch calling the correct functions.

**mips_test_interrupts_integrity()** - MOST LIKELY UNUSED, a remnant from debugging.

**arch_threads_init()** - a hack implemented only for IA32, tells the system to ignore the trap handler № 15. The block is related to old hardware errors, ignoring like this is considered normal. Most likely irrelevant now.

**threads_inited = 1** - Should fix. Happens due to mutexes/semaphors checking if the threads are initialized, yet quite a few functions are already threaded.

**phantom_import_main_thread()** - Theoretically can be forgotten about with no repercussions. Also, not sure, but it looks like the main thread has normal priority. Might be undesirable.

**phantom_request_timed_call(), hal_set_softirq_handler()** - both functions start the scheduler, and both can be called. Undesirable, I think.

**net_timer_init()** - The timer is done by creating a new thread (with a goto, should probably redo), and then running it in the background. Runs in a thread instead of a timed call since timed calls are based on interrupts and we can’t take up too much time in there. Could be potentially switched over to DPC, but it’s initialized later. Should check if possible.

**loadpci()** - The "whole world" thing should be changed. Also seems like the PCI devices are hardcoded.

**board_make_driver_map()** - Most of the hardware device drivers are hardcoded and are stored in global variables.

**probe_isa()** - Not sure why there is a HAS_PCI macro and no HAS_ISA. Also, the comment above ISA driver map states that “there are no network drivers on stage 0”. ISA seems to be often used for network cards, but I don’t think that would be important here. Most likely this is not needed since hardware-independent ISA drivers are impossibly rare.

**phantom_process_boot_options()** - Ugly “goto”.

**arm_test_interrupts_integrity()** - another disabled interrupts integrity test, this time for arm. Not sure why it’s exactly here and not near the MIPS test. Again, probably a remnant from the past and can be easily deleted.

**ethernet_init()** - Might be inefficient since ethernet_init is under HAVE_NET, but driver loading is not.

**net_stack_init()** - has 2 unused functions - socket_init() and net_control_init(), could be useful in the future.

**phantom_load_gdt()** - Not sure why this part is needed here. The comments also doubt the importance of this function.

**phantom_load_main_tss()** - Comments indicate this might not be needed.

**phantom_init_vm86()**:
// TODO -sizeof(int) needed?\
void *r0_s_end = r0stack+VM86_R0_STACK_SIZE-sizeof(int)\
Should check this one.

**phantom_bios_int_10()** - Should probably be generalized/renamed to something more understandable? Only exists for i386 (and ia32 by extension) for now, should at least have stubs for others.

**set_video_driver_bios_vesa_mode()** -This is needed for the special “VESA” driver. This is due to either the driver not accepting the driver data in phantom_start_video_driver or an interaction with multi-threading. **This is a hack.**

**init_main_event_q()** - Also, this function initializes the background, done as a window. Doesn’t sound too sensible to put it into queue initialization.

**pio_set_iobase_addr()** - Interestingly, this function is called even if no PCI IDE is found, might be erroneous? Or maybe this works with non-PCI devices? Doesn’t seem like it.

**parse_i_disk_ata()** - The sector size is hardcoded to 512, by the way, and the function only supports ATA, not ATAPI/CFATA.

**phantom_snap_threads_interlock_init()** - Not sure what vm_enter and vm_leave means in the context, as well as snapping. Also, not sure what ILck is.

*init_paging_device()** - There are board-dependent versions for some reason, most of them empty. Calls setup_simple_ide() again for some reason. Potentially from a different file/module.

**dpc_request_init()** - Inline, could be confusing.

**pager_fast_fsck()** - Seems like it’s supposed to also fix the disk, but it doesn’t.

**vm_map_init( N_OBJMEM_PAGES+1 )**\
// TODO BUG this +1 is due to allocator error:\
// allocator insists on trying to access the byte\
// just after the memory arena. Fix that and remove this +1 after.

**set_root_from_table()** - Very hardcoded.

**activate_all_threads()** - Should probably be renamed to follow the naming pattern for PVM functions, like pvm_activate_all_threads?

#### boot.S VESA code
VESA requires a very specific 16-bit real mode to be set up. The code in boot.S was meant to be able to switch to that 16-bit mode. Unfinished due to qemu not properly supporting this mode and no-one really using it anyway. Should probably be cleaned.


### Minor notes
Some functions are remapped based on architecture, like printf, putc and such.\
Kernel debugger, along with many useful debug functions, exist in the system, but the debugger is not accessible from anywhere. Should be implemented.\
Graphical/windowing system is embedded into the kernel, but it’s not completely needed. It should be moved outside.\
Would be nice to try to turn everything off with macros and see what’s wrong.\
“Creator” is used instead of the name due to it looking really weird in English in my opinion. (Mostly a note to self)