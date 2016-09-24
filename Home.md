Original: https://www.matthowlett.com/notes/2015/08/01/coreos-swap.html
Note: (it is better to create cloud-config and run this service automatically)

```
update_engine_client -check_for_update
sudo reboot
```

Put the following in `/etc/systemd/system/swapon.service`

```
[Unit]
Description=Turn on swap

[Service]
Type=oneshot
Environment="SWAPFILE=/512mb.swap"
RemainAfterExit=true
ExecStartPre=/usr/bin/touch ${SWAPFILE}
ExecStartPre=/usr/bin/chattr +C ${SWAPFILE}
ExecStartPre=/usr/bin/fallocate -l 512m ${SWAPFILE}
ExecStartPre=/usr/bin/chmod 600 ${SWAPFILE}
ExecStartPre=/usr/sbin/mkswap ${SWAPFILE}
ExecStartPre=/usr/sbin/losetup -f ${SWAPFILE}
ExecStart=/usr/bin/sh -c "/sbin/swapon $(/usr/sbin/losetup -j ${SWAPFILE} | /usr/bin/cut -d : -f 1)"
ExecStop=/usr/bin/sh -c "/sbin/swapoff $(/usr/sbin/losetup -j ${SWAPFILE} | /usr/bin/cut -d : -f 1)"
ExecStopPost=/usr/bin/sh -c "/usr/sbin/losetup -d $(/usr/sbin/losetup -j ${SWAPFILE} | /usr/bin/cut -d : -f 1)"

[Install]
WantedBy=local.target
```

```
sudo systemctl enable swapon.service
```
```
sudo systemctl start swapon
```
```
free
```