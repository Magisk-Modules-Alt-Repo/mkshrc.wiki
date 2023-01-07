# Magisk's Busybox was not linked.

The Busybox from Magisk can only executed as root, not as non-root user. This warning can be ignored 

# LD_LIBRARY_PATH problems

If you face any issues with the `LD_LIBRARY_PATH` variable comment it out in `/system/etc/mkshrc`.

> You may comment it out again, after an update.

# How to edit hostname

To change the hostname of the prompt need you edit the user based mkshrc

`/data/chuser/<USER>/home/.mkshrc` or `~/.mkshrc`

```shell
export HOSTNAME=$(getprop ro.product.device)
```
...then restart your terminal