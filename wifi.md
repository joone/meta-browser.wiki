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