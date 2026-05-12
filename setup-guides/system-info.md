# System Information 

## Objective 

This document records baseline system information for the Lubuntu Virtual Machine used in this HomeLab.

Documenting system information establishes an operation baseline and assits with troubleshooting, auditing, and future comparisons.

## Kernel Information

</> Bash
uname -a

... Output
Linux lubuntu 6.14.0-27-generic #27~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Tue Jul 22 17:38:49 UTC 2 x86_64 x86_64 x86_64 GNU/Linux

## Distribution Information

</> Bash
lsb_release -a

... Output
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.3 LTS
Release:        24.04
Codename:       noble


## Memory Usage

</> Bash
free -h

... Output
               total        used        free      shared  buff/cache   available
Mem:           962Mi       682Mi       103Mi        29Mi       363Mi       279Mi
Swap:          481Mi       304Mi       176Mi


## Disk Usage

</> Bash
df - h

... Output
Filesystem      Size  Used Avail Use% Mounted on
tmpfs            97M  1.3M   95M   2% /run
/dev/sr0        3.2G  3.2G     0 100% /cdrom
/cow            482M  196M  286M  41% /
tmpfs           482M  4.0K  482M   1% /dev/shm
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
tmpfs           482M  8.0K  482M   1% /tmp
tmpfs            97M  112K   97M   1% /run/user/1000
/dev/sda1       9.8G  7.0G  2.3G  76% /tmp/calamares-root-q_2ubhpt

## CPU Information

</> Bash
lscpu

... Output
Architecture:             x86_64
  CPU op-mode(s):         32-bit, 64-bit
  Address sizes:          39 bits physical, 48 bits virtual
  Byte Order:             Little Endian
CPU(s):                   1
  On-line CPU(s) list:    0

(The command will output more information, however only the first few lines were copied here)





