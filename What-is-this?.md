When I first found this repo I had no clue what Tiny Core Linux was. However, I was quite familiar with Docker and librespot and so I dove in and started trying to make this work.

These are mostly notes to myself about what I had to do to get this to work:

First: This requires Docker. So make sure you have that.

Now to get the extension on the player:

1. Clone the repo and run `./make.sh`
2. This creates a `build/pcp-librespot-armhf.tcz` file (and one for ARM64 but I am installing on a Pi 3B+)
3. Copy this file to the piCoreplayer: `scp build/pcp-librespot-armhf.tcz tc@bedroomstereo:/etc/sysconfig/tcedir/optional/pcp-librespot.tcz`
4. Modify `/etc/sysconfig/tcedir/onboot.lst` and add `pcp-librespot.tcz` at the end.
5. Reboot the drive.

How I got this to work:

First, now librespot requires IPv6 and the piCoreplayer doesn't support that by default. I had to install the `ipv6-netfilter-6.6.67-pcpCore-v7.tcz` extension. (`tce-load -wi ipv6-netfilter-6.6.67-pcpCore-v7`) or use the Extensions webpage.

Then I added `/usr/local/etc/init.d/librespot start` to the User Commands section on the Tweaks page

<img width="985" height="96" alt="image" src="https://github.com/user-attachments/assets/506118b5-508f-4d96-9bab-a44c14c72732" />

Save and Reboot!

Now it should launch librespot and be discoverable on Spotify.