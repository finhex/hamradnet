[user@os scripts]$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), allow (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
Anywhere on waydroid0      ALLOW IN    Anywhere
9993/udp                   ALLOW IN    Anywhere                   # ZeroTier
6112 on ztv7l4wsxf         ALLOW IN    Anywhere                   # Warcraft III LAN over ZeroTier
Anywhere on hamrad0        ALLOW IN    Anywhere                   # HamRadNet: traffic from your HamRadNet networks
22000 (syncthing)          ALLOW IN    Anywhere
21027/udp (syncthing)      ALLOW IN    Anywhere
27000:27050/udp            ALLOW IN    Anywhere
27015:27050/tcp            ALLOW IN    Anywhere
30502/udp                  ALLOW IN    Anywhere
29544                      ALLOW IN    Anywhere                   # Rimworld Multiplayer
Anywhere (v6) on waydroid0 ALLOW IN    Anywhere (v6)
9993/udp (v6)              ALLOW IN    Anywhere (v6)              # ZeroTier
6112 (v6) on ztv7l4wsxf    ALLOW IN    Anywhere (v6)              # Warcraft III LAN over ZeroTier
Anywhere (v6) on hamrad0   ALLOW IN    Anywhere (v6)              # HamRadNet: traffic from your HamRadNet networks
22000 (syncthing (v6))     ALLOW IN    Anywhere (v6)
21027/udp (syncthing (v6)) ALLOW IN    Anywhere (v6)
27000:27050/udp (v6)       ALLOW IN    Anywhere (v6)
27015:27050/tcp (v6)       ALLOW IN    Anywhere (v6)
30502/udp (v6)             ALLOW IN    Anywhere (v6)
29544 (v6)                 ALLOW IN    Anywhere (v6)              # Rimworld Multiplayer

Anywhere                   ALLOW FWD   192.168.122.0/24
Anywhere on wlan0          ALLOW FWD   Anywhere on waydroid0
Anywhere (v6) on wlan0     ALLOW FWD   Anywhere (v6) on waydroid0
