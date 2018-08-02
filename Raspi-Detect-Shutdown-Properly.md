# Detect Raspi Shut Down Properly

If you want the Pi to be able to tell you (via email notification or whatever) that it was not shut down properly the last time it was active, a simple solution is to arrange for a simple script that (a) runs at startup and creates a flag file and (b) runs at shutdown and deletes the flag file. At startup, you check if the flag file exists before you create it, and if you find it, send out your alert.

For example...

A `systemd` unit and a script could take care of this. Place the following in `/etc/systemd/system/powercheck.service`:

```
[Unit]
Description=Detect if system was shut down cleanly
After=network.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/powercheck start
ExecStop=/bin/powercheck stop

[Install]
WantedBy=multi-user.target
```

And `/bin/powercheck` is a script that looks like this:

```sh
#!/bin/sh

FLAG=/etc/poweroff-flag-file

if [ "$1" = "start" ]; then
  if [ -f "$FLAG" ]; then
    echo "Detected impropert shutdown" >&2
    (
    echo 'Detected improper shutdown'
    stat $FLAG | awk '/Modify/ {$1="Power On:"; print}'
    ) | mail -s 'Improper shutdown' you@example.com
  fi

  date >  "$FLAG"
elif [ "$1" = "stop" ]; then
  rm -f $FLAG
fi
```

This presumes that your Pi is properly configured to send email. An alternative would be to POST data to some sort of alerting web service.

With those in place, just:

```bash
systemctl enable powercheck
```

And you should be all set.

## Credits
- [A](https://raspberrypi.stackexchange.com/a/42193/39762)