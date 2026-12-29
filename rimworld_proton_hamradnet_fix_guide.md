# How We Solved RimWorld Multiplayer (Proton) + HamRadNet Hosting on CachyOS

This guide documents the root causes and exact fixes for hosting **RimWorld Multiplayer** (Workshop ID `3825809806`) via direct IP over **HamRadNet** (or LAN/public IP) on Linux (CachyOS) using Steam Proton.

## Issue 1: RimWorld Host Crash Under Proton (`0x80090029`)

### Symptoms

* Clicking **Host Lobby** or running `Start-Server.exe` under Proton failed with `Opening the server failed.` and generated an 8-character diagnostic report code.

* Logs showed:
  `ColonyTogether.HostIdentityException: Host identity generate failed` → `CryptographicException: Unknown error (0x80090029)` inside `CngKey.Create` / `CopyWithEphemeralKey`.

* Copying the native Linux `host-certificate.pfx` into Proton also failed because Linux generated an **ECDSA** (`id-ecPublicKey`) certificate using modern PFX encryption, which Wine's `crypt32.dll` rejects.

### Root Cause

Before opening TCP port `29544`, the mod generates a self-signed TLS certificate (`host-certificate.pfx`). Under Wine/Proton, Windows CNG cryptography (`ncrypt.dll` / `bcrypt.dll`) is not fully implemented, so certificate generation crashes before the server socket can bind.

### Solution

Pre-generate a Wine-compatible **RSA-2048** `host-certificate.pfx` using legacy **3DES / SHA-1** PFX encryption, subject `/CN=Colony Together`, and an empty password, then place it into the Proton prefix so the mod loads it directly instead of calling Windows CNG.

1. **Close RimWorld and stop any leftover Wine/server processes:**

   ```bash
   pkill -9 -f "Start-Server|RimWorldWin64"
   pkill -9 wineserver
   ```

2. **Generate and install the legacy RSA-2048 `host-certificate.pfx`:**

   ```bash
   CLIENT_PRIV="$HOME/.local/share/Steam/steamapps/compatdata/294100/pfx/drive_c/users/steamuser/AppData/LocalLow/Ludeon Studios/RimWorld by Ludeon Studios/ColonyTogetherPrivate"
   SRV_PRIV="$HOME/.local/share/Steam/steamapps/compatdata/294100/pfx/drive_c/users/steamuser/AppData/LocalLow/Ludeon Studios/Rimworld Multiplayer Server/ColonyTogetherPrivate"

   mkdir -p "$CLIENT_PRIV" "$SRV_PRIV"

   openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
     -keyout /tmp/rmp_host.key -out /tmp/rmp_host.crt \
     -subj "/CN=Colony Together"

   openssl pkcs12 -export -out /tmp/host-certificate.pfx \
     -inkey /tmp/rmp_host.key -in /tmp/rmp_host.crt \
     -passout pass: -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES -macalg sha1

   cp -v /tmp/host-certificate.pfx "$CLIENT_PRIV/host-certificate.pfx"
   cp -v /tmp/host-certificate.pfx "$SRV_PRIV/host-certificate.pfx"
   rm -f /tmp/rmp_host.key /tmp/rmp_host.crt /tmp/host-certificate.pfx
   ```

3. **Verify RimWorld opens port `29544`:**
   Launch RimWorld under Proton, click **Multiplayer → Host → Host Lobby**, and confirm the listening socket:

   ```bash
   sudo ss -tulnp | grep 29544
   ```

   Expected result: `LISTEN` lines bound to `0.0.0.0:29544` and `[::]:29544`.

## Issue 2: HamRadNet 90-Second Disconnect Loop & Network Creation Timeout

### Symptoms

* HamRadNet showed `the coordinator did not answer in time` when attempting to create a network.

* Daemon logs showed an exact 90-second disconnect/reconnect loop (`WARN hamradnet::daemon: control connection closed`).

* `sudo ss -tunp | grep -i hamrad` revealed two simultaneous TCP sockets to `203.0.113.10:7777`, with **`146,010` bytes** stuck unread in `Recv-Q` on the old daemon process.

### Root Cause

The `hamradnet.service` daemon had a wedged TCP control socket. Because it stopped reading control traffic, heartbeats timed out every 90 seconds and `Create network` requests never received a response.

### Solution

Close the GUI, restart `hamradnet.service` to flush the wedged socket, and create/join the network cleanly.

1. **Close `hamradnet-gui` and restart the daemon:**

   ```bash
   pkill -f hamradnet-gui
   sudo systemctl restart hamradnet.service
   ```

2. **Verify the socket backlog is cleared (`Recv-Q = 0`) and check status:**

   ```bash
   sudo ss -tunp | grep -i hamrad
   hamradnet status
   ```

   Expected result: A single `ESTAB` connection with `0` in `Recv-Q`, and a clean virtual IP (e.g., `10.0.0.2`).

3. **Create and join the network via CLI:**

   ```bash
   hamradnet create --password <yourpassword> RimWorld
   hamradnet join <NETWORK-ID> --password <yourpassword>
   hamradnet status
   ```

## Opening Ports & Firewall Setup (UFW & Router)

### 1. Linux Firewall (UFW)

Check your current firewall rules first:

```bash
sudo ufw status verbose
```

Choose the rule that matches how your friend is connecting:

* **Option A — Over HamRadNet (`hamrad0`):**
  Allow incoming traffic on the `hamrad0` virtual interface (or restrict it to TCP port `29544` only):

  ```bash
  sudo ufw allow in on hamrad0 comment 'HamRadNet'
  # Or port-specific:
  # sudo ufw allow in on hamrad0 to any port 29544 proto tcp comment 'RimWorld Multiplayer HamRadNet'
  ```

* **Option B — Over ZeroTier (e.g., `ztXXXXXXXX`):**

  ```bash
  sudo ufw allow in on ztXXXXXXXX to any port 29544 proto tcp comment 'RimWorld Multiplayer ZeroTier'
  ```

* **Option C — Over Local LAN or Public Internet:**
  Open TCP port `29544` on all interfaces:

  ```bash
  sudo ufw allow 29544/tcp comment 'RimWorld Multiplayer'
  ```

Reload and verify:

```bash
sudo ufw status
```

### 2. Router Port Forwarding (Only Needed Without HamRadNet / VPN)

* **If using HamRadNet or ZeroTier:** You do **not** need router port forwarding. Ignore the yellow in-game warning about forwarding TCP port `29544`.

* **If hosting directly over the public internet:**

  1. Find your PC's local LAN IP:

     ```bash
     ip -4 -o addr show dev wlan0 | awk '{split($4,a,"/"); print a[1]}'
     ```

     *(Replace `wlan0` with `eth0`/`enp...` if using Ethernet.)*

  2. Log into your router's admin page (usually `192.168.1.1` or `192.168.0.1`).

  3. Create a **Port Forwarding** rule:

     * **Protocol:** `TCP`

     * **External / Internal Port:** `29544`

     * **Destination / Local IP:** Your PC's local LAN IP

  4. Get your public IP (`curl -4 ifconfig.me`) to put into RimWorld's **Join code** box.

## Connecting Friends Over Direct IP (HamRadNet)

1. **Friend joins HamRadNet:**

   * Ensure your friend's HamRadNet client uses the same coordinator (`203.0.113.10:7777`).

   * Have them join your network ID with the password:

     ```bash
     hamradnet join <NETWORK-ID> --password <yourpassword>
     ```

   * Verify the link on the host:

     ```bash
     hamradnet peers
     ping -c 4 <friend-10.0.0.x-ip>
     ```

2. **Share the RimWorld Join Code:**

   * Get your current `hamrad0` IPv4 address:

     ```bash
     ip -4 -o addr show dev hamrad0 | awk '{split($4,a,"/"); print a[1]}'
     ```

   * In RimWorld's hosted lobby, paste that IP (e.g., `10.0.0.2`) into the top box under **Join code**.

   * Click **Copy code** and send it to your friend to paste in **Multiplayer** (matching RimWorld version, **Harmony**, **Rimworld Multiplayer**, and mod load order).

## Optional: Dedicated Server (`Start-Server.exe`) & Disabling Steam Relay

If you want to run the standalone dedicated server instead of hosting inside the game client:

1. **Disable `SteamRelay` and `OpenRouterPort` (UPnP) in `server.json`:**

   ```bash
   SRV_JSON="$HOME/.local/share/Steam/steamapps/compatdata/294100/pfx/drive_c/users/steamuser/AppData/LocalLow/Ludeon Studios/Rimworld Multiplayer Server/server.json"
   sed -i 's/"SteamRelay": true/"SteamRelay": false/; s/"OpenRouterPort": true/"OpenRouterPort": false/' "$SRV_JSON"
   ```

2. **Match Proton versions to avoid `wine client error:0: version mismatch 938/931`:**

   * In Steam, right-click **RimWorld → Properties → Compatibility**, check **Force the use of a specific Steam Play compatibility tool**, and select **Proton Experimental**.

   * Clear any leftover `wineserver` before launching:

     ```bash
     pkill -9 wineserver
     ```

3. **Launch `Start-Server.exe` with the matching Proton build:**

   ```bash
   CONFIG="$HOME/.local/share/Steam/steamapps/compatdata/294100/config_info"
   PROTON_ROOT=$(sed -n '2{s|/files/.*||; s|/dist/.*||; p}' "$CONFIG")

   STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
   STEAM_COMPAT_DATA_PATH="$HOME/.local/share/Steam/steamapps/compatdata/294100" \
   "$PROTON_ROOT/proton" run \
   "$HOME/.local/share/Steam/steamapps/workshop/content/294100/3825809806/Server/Start-Server.exe"
   ```

   * Connect to `127.0.0.1:29544` from the host PC, and `<your-hamrad0-ip>:29544` from your friend's PC.

## Troubleshooting Quick Reference

* **Friend gets a timeout:** Confirm `hamradnet peers` shows them online, test `ping` between your `10.0.0.x` IPs, verify `sudo ss -tulnp | grep 29544` is listening, and check `sudo ufw status`.

* **HamRadNet IP changed after restart:** Always check `hamradnet status` or `ip -br addr show hamrad0`—your virtual IP can change (e.g., `10.0.0.3` → `10.0.0.2`), and you must update the IP in RimWorld's **Join code** box to match.

* **Inspecting future RimWorld host crashes:** Detailed crash traces are saved as `.zip` files in:
  `~/.local/share/Steam/steamapps/compatdata/294100/pfx/drive_c/users/steamuser/AppData/LocalLow/Ludeon Studios/RimWorld by Ludeon Studios/Config/RimworldMultiplayer/Stats/diagnostics/`