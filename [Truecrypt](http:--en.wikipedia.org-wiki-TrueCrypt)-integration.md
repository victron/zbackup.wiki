Actually every times script check for device simply checking error code `ls /dev/disk/by-partuuid/<partuuid>` on Linux
 or `ls /dev/gptid/<partuuid>` on FreeBSD.
In failure case request user to connect USB disk.

After it, script could attach truecrypt volume `truecrypt --filesystem=none --slot=1 /dev/gptid/<partuuid>`
And detach it at the end of work `truecrypt -d /dev/gptid/<partuuid>`