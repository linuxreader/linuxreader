# 

```bash
distrobox create -n ubuntu-real -i ubuntu:24.04
distrobox enter ubuntu-real
```

```bash
# 1. Copy the .deb somewhere the _apt user can read (silences the permission notice)
cp ~/Downloads/spotiflyer_3.6.3-1_amd64.deb /tmp/

# 2. Update and install the tools the postinst script expects
sudo apt update
sudo apt install -y xdg-utils desktop-file-utils shared-mime-info

# 3. Install the package (use a path, not a bare filename).
#    It will unpack, then fail at configure with the xdg-desktop-menu error. That's expected.
sudo apt install /tmp/spotiflyer_3.6.3-1_amd64.deb

# 4. Neutralize the failing menu call in the postinst script and finish configuring
sudo cp /var/lib/dpkg/info/spotiflyer.postinst /root/spotiflyer.postinst.bak
sudo sed -i 's/^\([[:space:]]*\)xdg-/\1true # xdg-/' /var/lib/dpkg/info/spotiflyer.postinst
sudo dpkg --configure -a

# 5. Verify
dpkg -s spotiflyer | grep Status

# 6. Register the desktop file by hand (the step the postinst would have done) and export to the host
sudo cp /opt/spotiflyer/lib/spotiflyer-SpotiFlyer.desktop /usr/share/applications/
distrobox-export --app spotiflyer
```

To skip the failure in step 3, you could stub out `xdg-desktop-menu` before installing. I haven't tested that route, so the sequence above is the one I know works:

```bash
printf '#!/bin/sh\nexit 0\n' | sudo tee /usr/local/bin/xdg-desktop-menu >/dev/null
sudo chmod +x /usr/local/bin/xdg-desktop-menu
sudo apt install /tmp/spotiflyer_3.6.3-1_amd64.deb
sudo rm /usr/local/bin/xdg-desktop-menu
```