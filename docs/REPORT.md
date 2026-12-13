kernel/syscall.h \
we should add proper number for syscall, because in syscall.c we have this code
```
if (num > 0 && num < NSYSCALL && handlers[num]) tf->a0 = (uint64)handlers[num](tf);
``` 
we must shift NSYSCALL to avoid condition break.
```
#define SYS_getppid     24
#define NSYSCALL        25
```  


then we add to sysproc.c
```
int sys_getppid(struct trapframe *tf) {
  (void)tf;
  struct proc *p = myproc();
  return p ? p->parent_pid : -1;
}
```
just exactly like sys_getpid, returning ppid.

in syscall.c we need to add handlers
```
int sys_getppid(struct trapframe *);
[SYS_getppid] = sys_getppid,
```

then after in user/user.h we add `int getppid(void);` and add to ulib.c this code
```
int getppid(void) { return (int)usyscall(SYS_getppid, 0, 0, 0, 0, 0); }
```
these implement the user space code using a proper access.


tests:

```
elliot-alderson@elliot-alderson-Platform:~/h4x/H4X$ dos2unix scripts/check-assignments.sh
dos2unix scripts/smoke-qemu.sh
dos2unix: converting file scripts/check-assignments.sh to Unix format...
dos2unix: converting file scripts/smoke-qemu.sh to Unix format...
elliot-alderson@elliot-alderson-Platform:~/h4x/H4X$ sh scripts/check-assignments.sh
[H4X] assignment hooks present
elliot-alderson@elliot-alderson-Platform:~/h4x/H4X$ make test
[H4X] build smoke test passed
[H4X] assignment hooks present
elliot-alderson@elliot-alderson-Platform:~/h4x/H4X$ make qemu-smoke
sh scripts/smoke-qemu.sh
[H4X] QEMU smoke test passed
```

OS tests

```
elliot-alderson@elliot-alderson-Platform:~/h4x/H4X$ make qemu
qemu-system-riscv64 -machine virt -bios none -kernel build/kernel.elf \
        -nographic -monitor none -serial stdio

H4X booting...
[ok] kalloc
[vm] bare identity mapping enabled; Sv39 is an extension point
[ok] vm
[ok] proc
[ok] fs
[bio] buffer cache ready
[log] transactional hooks ready
[virtio] disk hook ready (in-memory image)
[ok] timer
[ok] trap
[ok] init pid=1, shell pid=2
[ok] entering user mode; type help


H4X user space online.
init: starting interactive shell (pid 2)
Type 'help' for commands.
H4X[1]:/$ getppid
1
H4X[1]:/$ shell
Entering shell level 2 (pid 3). Type exit to return.
Type 'help' for commands.
H4X[2]:/$ getppid
2
H4X[2]:/$ ps
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    SLEEPING  sh  1
3    RUNNING  sh  2
H4X[2]:/$ shell
Entering shell level 3 (pid 4). Type exit to return.
Type 'help' for commands.
H4X[3]:/$ shell
Entering shell level 4 (pid 5). Type exit to return.
Type 'help' for commands.
H4X[4]:/$ shell
Entering shell level 5 (pid 6). Type exit to return.
Type 'help' for commands.
H4X[5]:/$ exit
Returned to shell level 4.
H4X[4]:/$ shell
Entering shell level 5 (pid 7). Type exit to return.
Type 'help' for commands.
H4X[5]:/$ ps
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    SLEEPING  sh  1
3    SLEEPING  sh  2
4    SLEEPING  sh  3
5    SLEEPING  sh  4
7    RUNNING  sh  5
H4X[5]:/$ getppid
5
H4X[5]:/$
```