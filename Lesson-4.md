Here we have a point of departure between theory and practice. In theory, cost doesn't matter. We can have an unlimited amount of any resource. Hence, 16GiB of memory in a virtual computer.

In actual computers, you have to pay for every bit. Further, some kinds of memory cost more than others and have different properties. For modern microcontrollers, two kinds of memory (in addition to registers) are in use.

Also right now, there is no way for the machine to communicate with the outside world. We need to have some way to attach input/output devices. Once again, there is an Intel way, and an ARM way.

== Random Access Memory (RAM) ==
Random Access Memory is referred to as such because you can access any part of the memory in any arbitrary pattern. You can read the first cell, then the last cell, then some cell in between, without any delay. This is as opposed to something like a tape, where you have to wind a big mechanical part to some position before the data can be read. Yes, mechanical memories like this have been used as main memory in some devices. It wasn't quite this bad, but a drum (like a hard disk, but the data is on the outside of a spinning cylinder rather than top and bottom of spinning disks) has been used. On such devices, you had to wait and schedule memory access.

Even more important than this now, is the fact that any cell of RAM can be either read or written. This kind of memory responds equally well to LDR or STR instructions.