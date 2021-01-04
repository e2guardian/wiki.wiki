### How to Enable Core Dump with systemd and E2guardian: 

In computing, a core dump (in Unix parlance), memory dump, or system dump[1] consists of the recorded state of the working memory of a computer program at a specific time, generally when the program has crashed or otherwise terminated abnormally.[2] In practice, other key pieces of program state are usually dumped at the same time, including the processor registers, which may include the program counter and stack pointer, memory management information, and other processor and operating system flags and information. Core dumps are often used to assist in diagnosing and debugging errors in computer program [wikipedia](https://en.wikipedia.org/wiki/Core_dump)


To activate you have to create or edit, two files:

/etc/security/limits.d/core.conf

/etc/sysctl.d/core.conf

And directory:

/var/coredumps


Allow dump from root

/etc/security/limits.d/core.conf


root       hard        core        unlimited

root       soft        core        unlimited


Allow Dump from Daemons

To allow all daemons witch are started by systemd to core dump.

Edit: /etc/systemd/system.conf add following

DefaultLimitCORE=infinity

Edit: /etc/sysctl.d/core.conf add following

kernel.core_pattern = /var/coredumps/core-%e-sig%s-user%u-group%g-pid%p-time%t

kernel.core_uses_pid = 1

fs.suid_dumpable = 2

And now to activate this settings reboot the server.

Make a test:

ps -edf |grep e2
e2guard+ **11806**     1  8 12:13 ?        00:00:14 /usr/sbin/e2guardian
root     17096  6124  0 12:16 pts/0    00:00:00 grep e2

kill -3 **11806** 

A core should generated in /var/coredumps/
