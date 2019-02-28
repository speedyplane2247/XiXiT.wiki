# Here is a list of OpCodes.
## Opcode 1
Opcode 1 occurs when a memory value is written / read bigger than it can receive.
## Opcode 2 
Opcode 2 occurs when a value attempts to buffer overflow RAM addresses.
## Opcode 55
Opcode 55 occurs when something is trying to write to a direct sector with an invalid size.
## Opcode 56
Opcode 56 occurs when a file is read with a larger sector size than the BIOS allows.
## Opcode 999
Opcode 999 occurs when the kernel  / BIOS / RAM is modified to upload a value bigger than the system can support. This is usually resulted from buffer overflows, attempts of those, corrupted RAM, and other critical things. This can also come from malware that has infiltrated the RAM.