# I-TASSER

## exp.dat: Line-XXX is missed !!!!!!

### Problem

- /I-TASSER4.4/bin/solve does not run properly on a 64-bit system, giving this error in your I-TASSER output files for a sequence.
- If you try running it manually, you get this error:

        ./solve: /lib/ld-linux.so.2: bad ELF interpreter: No such file or directory

### Solution

- Download this executable: [https://github.com/nmih/ssbio/blob/master/ssbio/etc/solve](https://github.com/nmih/ssbio/blob/master/ssbio/etc/solve), obtained from [here](http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/57).
- Replace /I-TASSER4.4/bin/solve with the new file, and try running:

        ./solve

### Sources

1. http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/3464#comment-3089
2. http://zhanglab.ccmb.med.umich.edu/bbs/?q=node/57#comment-181