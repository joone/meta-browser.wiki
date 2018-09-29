```
  # Wifi setup
    ip link set wlan0 up
    if [ ! -d /etc/wpa_supplicant ]; then
        mkdir -p /etc/wpa_supplicant/
        wpa_passphrase XT16502011 03010815 >/etc/wpa_supplicant/file.conf
    fi
    wpa_supplicant -B -iwlan0 -Dnl80211 -c/etc/wpa_supplicant/file.conf
    iw dev wlan0 link
    udhcpc -i wlan0
```

```
ommit 65d426a184a15b7f6342d7c00707f7006776a24e
Author: Joone Hur <joone.hur@intel.com>
Date:   Mon Jul 23 17:46:12 2018 -0700

    Add support for Wifi

diff --git a/meta/recipes-connectivity/neard/neard/neard.in b/meta/recipes-connectivity/neard/neard/neard.in
index a47d4d9..66ee329 100644
--- a/meta/recipes-connectivity/neard/neard/neard.in
+++ b/meta/recipes-connectivity/neard/neard/neard.in
@@ -24,6 +24,15 @@ set -e

 do_start() {
        $DAEMON
+    # Wifi setup
+    ip link set wlan0 up
+    if [ ! -d /etc/wpa_supplicant ]; then
+        mkdir -p /etc/wpa_supplicant/
+        wpa_passphrase XT16502011 03010815 >/etc/wpa_supplicant/file.conf
+    fi
+    wpa_supplicant -B -iwlan0 -Dnl80211 -c/etc/wpa_supplicant/file.conf
+    iw dev wlan0 link
+    udhcpc -i wlan0
 }

 do_stop() {

```