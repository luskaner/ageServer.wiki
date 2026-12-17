# General

****Q**: Can I play online?**

**A**: You need to use an Online-like Battle Server. Alternatively, using a LAN Battle Server (if the game supports it), a third-party VPN solution like [ZeroTier](https://www.zerotier.com/), [Radmin VPN](https://www.radmin-vpn.com/) or [Hamachi](https://vpn.net/) is needed. The solution must support **UDP broadcast** (*UDP multicast* support is recommended too), at least **support the number of users you will play together in a single network** (at least 8-12 is recommended), and **low latency for a lag-free gaming**. Other features to look for could be cross-platform support and being free so everyone can join.

*Note 1: Support is not provided with these software.*

*Note 2: See the [terms](https://github.com/luskaner/ageLANServer?tab=readme-ov-file#additional-terms-of-use-for-the-downloadable-package) to understand when this is acceptable.*

****Q**: Can I use the server without launcher?**

**A**: Absolutely, you will need to make sure the system **resolves the server domain to the server IP** instead of the official one:
* Game before late 2023 (except AoE 2: DE): `aoe-api.reliclink.com` with server version v1.7.2 or later (experimental).
* Game after late 2023 (except AoE 2: DE): `aoe-api.worldsedgelink.com`.
* AoE II after march 2025: `pb-live-release1-api.worldsedgelink.com`, `pb-live-release2-api.worldsedgelink.com`...Etc with server version v1.7.2 or later. As new release come, `pb-live-release2-api.worldsedgelink.com`, `pb-live-release3-api.worldsedgelink.com`... appear and 'arthurlive-api.worldsedgelink.com' for macOS native build.
* AoE III: "api.ageofempires.com" (apart from the base domain).
* AoE IV (old): `aoeliverelease1-api.worldsedgelink.com` and aoeliverelease2-api.worldsedgelink.com.
* AoE IV (current): `dr-activerelease1-api.worldsedgelink.com`... (the number increases as with AoE II), "ED603.playfabapi.com", "api-dr.ageofempires.com".
* AoM: `athens-live-api.worldsedgelink.com` [~2024] or `andromeda-live-release-api1.worldsedgelink.com`... [~2025] (the number increases as with AoE II), "C15F9.playfabapi.com", "api.ageofempires.com".

If you are unsure, you may map all just in case. Plus, `cdn.ageofempires.com` will need to be mapped if the server is down or in maintenance and the client's PC has internet.

Also, you must **trust the server certificate** (as stored in `resources/certificates/cacert.pem` for AoE IV/AoM and the one store in `resources/certificates/selfsigned_cert.pem` for the rest of the games). 

*Note: If using a compatible custom Steam launcher, you may use [this](https://github.com/luskaner/ageLANServerLauncherCompanion#age-fake-host).*

****Q**: Does the server communicates with the internet?**

**A**: Yes, by default, it will act as proxy for api.ageofempires.com and cdn.ageofempires.com and will also do a DNS query for it. It will also query https://api.ipify.org to get the public IP. When setting the server's authentication to other than 'disabled' it will authenticate with the official servers. **Nonetheless, the server will work without internet and can be set to not use it with `Internet.Enabled` as `false`.**

****Q**: Does the launcher communicates with the internet?**

**A**: The only outbound connections is to check for possible hosts mappings. It will check the domains explained in "Can I use the server without launcher?" **Nonetheless, the launcher will work without internet and can be set to not use it with `Internet` as `false`.**

****Q**: Does the server store any data?**

**A**: Yes, persistent user data is saved in `resources/userData` per game. Also, advanced debug/request logs (disabled by default).

****Q**: Does the launcher modify any game files?**

**A**: Yes (except AoE I: DE and AoE IV: AE), it will temporarily add the server certificate to the `cacert.pem` file.

****Q**: Can using the launcher/server get me banned?**

**A**: If using different separate user profiles (not shared with the official server) and the original binaries according to our ToU, it shouldn't, but there are no guarantees.

****Q**: My antivirus detect some of the executables as virus, why?**

**A**: There are no viruses, some antivirus can falsely detect some binaries as virus, specially those antivirus with careless use of AI. Being programmed in Go, some antivirus detect it as malware. Also, the launcher binaries are more likely to be detected due to modifying the host file and the certificate store. You may use [VirusTotal](https://virustotal.com) to check with multiple antivirus and see that the vast majority (90%+) of Antiviruses do not flag it as a virus. If you are still not convinced, as this is an open-source project, you may review the code and build it yourself.

****Q**: What do all the binaries in `server`/`launcher`/`battle-server-launcher`/ archives do?**

**A**: Look for the respective README.md files:
* [Launcher](https://github.com/luskaner/ageLANServer/tree/main/launcher):
  * [Agent](https://github.com/luskaner/ageLANServer/tree/main/launcher-agent).
  * [Config](https://github.com/luskaner/ageLANServer/tree/main/launcher-config).
  * [Config-Admin](https://github.com/luskaner/ageLANServer/tree/main/launcher-config-admin).
  * [Config-Admin-Agent](https://github.com/luskaner/ageLANServer/tree/main/launcher-config-admin-agent).
* [Battle-Server-Manager](https://github.com/luskaner/ageLANServer/tree/main/battle-server-manager).
* [Server](https://github.com/luskaner/ageLANServer/tree/main/server):
  * [GenCert](https://github.com/luskaner/ageLANServer/tree/main/server-genCert).
  * [Config GUI](https://github.com/luskaner/ageLANServer/tree/main/gui/config/server).

****Q**: What do you mean with a "custom launcher"?**

**A**: A Steam emulator like [Goldberg](https://github.com/Detanup01/gbe_fork) that enables you to play without having connectivity to the Steam server. This will not be sufficient to play without internet as the game has additional checks in place. Check my other [project](https://github.com/luskaner/ageLANServerLauncherCompanion) for more info and a solution.

****Q**: Can you provide the so-called "custom launcher" to run the game without requiring the internet?**

**A**: No, legal copyright laws don't allow me to do that as it also bypasses the need to have bought the game (and its DLC's) not just the offline requirement. However, instructions for you to download (and configure) it are available in my other [project](https://github.com/luskaner/ageLANServerLauncherCompanion).

****Q**: Which are the compatible versions regarding the server and launcher?**

**A**: See this table:

| Server           | Launcher               | Notes                                                                        |
|------------------|------------------------|------------------------------------------------------------------------------|
| 1.0.X - 1.1.X    | Matching minor version | -                                                                            |
| v1.2.X - v1.4.X  | v1.2.X - v1.4.X        | -                                                                            |
| v1.5.X - v1.7.1  | v1.2.X - v1.4.X        | Requires server `[Announcement].Broadcast` set to true and `Games` include `age2`.  |
| v1.5.X - v1.7.1  | v1.5.X - v1.7.1        | -                                                                            |
| v1.7.2 - v1.9.0 | v1.7.2 - v1.9.0      | -                                                                            |
| v1.10.X| v1.10.X | -                                                                            |
| v1.11.X - v1.16.X | v1.11.X - v1.16.X      | Except: v1.13.X or higher with AoE IV enabled    |
| v1.13.X - v1.16.X  | v1.13.X - v1.16.X  | AoE II: DE on macOS native require v1.15.X or higher |
| v2.0.0 or higher | v2.0.0 or higher | - |

Open a new [issue](https://github.com/luskaner/ageLANServer/issues/new/choose) if you **need** to use an older version.

*Note: using an older and/or mismatching version is not supported nor recommended.*

****Q**: Which connections do the launcher/server make?**

**A**:
* Server: 
  * TCP: 443 (Outbound, Fixed) - when setting the authentication to other than 'disabled' it will communicate with the official servers
  * TCP: 443 (Inbound, Fixed) - interfaces depending on the `Games.<game>.Hosts` set in the config.
  * UDP: 31978 (Inbound, Configurable) - if `[Announcement].Enabled` is true; *same interfaces as the previous.*
  * UDP: 31978 (Multicast, Inbound, Configurable) - if `[Announcement].Enabled` and `[Announcement].Multicast` are true; *same interfaces as the previous.*
  * TCP: Configurable (random by default) ports if enabling the embedded Battle Server.
* Launcher: 
  * TCP 443 (Unicast, Outbound): 
    * `ServerHost` (Configurable) - `ServerHost` is auto if launcher started the server, otherwise `[Server].Host` set.
    * *hosts explained in 'Can I use the server without launcher?'* (IPv4, IPv6): to test if the host mapping is successful. 
  * UDP: 31978 (Broadcast, Outbound, Configurable) - *only if `[Server].AnnouncePorts` is not empty; all interfaces*.
  * UDP: 31978 (Multicast, Outbound, Configurable) - *only if `[Server].AnnounceMulticastGroups` is not empty; all interfaces*.
  * UDP: 9999 (AoE II-III) / 8888 (AoE I), (Broadcast, Fixed port) - *only if `[Config].CanBroadcastBattleServer` resolves to `true`*:
    * (Inbound, IPv4, IPv6) - *most priority interface.*
    * (Outbound) - *all except the most priority interface.*

*Note 2: Unless otherwise stated, all is just `IPv4`*.

****Q**: Which versions of the games are supported?**

* AoE I: DE: Stay on the last version for best compatibility (as development is, pretty much, non existent).
* AoE II: DE: Stay on the last version for best compatibility (or at most, 1 version behind). Using older versions may require also the use of an older server version (specifically, it's data).
* AoE III: DE: Stay on the last version for best compatibility (or at most, 1 version behind).
* AoE IV: AE / AoM: RT: Stay 1 (or 2) versions behind for best compatibility, specially around DLC releases.

*Note: There is experimental support for game versions older than 2024 (except AoE II: DE).*

****Q**: Which other games could be supported in the future?**

**A**: Other Relic games can be supported, like Company of Heroes: 2, Company of Heroes: 3, Warhammer 40000: Dawn of War - Definitive Edition and Warhammer 40000: Dawn of War III

****Q**: Why is there no console version of the launcher?**

**A**: The consoles are a locked down system which does not allow any of system/folder configurations changes required by the launcher. The minimum being resolving the host(s) to the LAN server (which could be worked around by using a local and custom DNS server), and installing a certificate which is not possible at all.

# Windows

****Q**: How do I disable the dialog that asks for confirmation when I try to run an executable/script?**

**A**: You need to manually go in the properties of each `exe`/`bat` file (and their `bin` subdirectories) and [unblock](https://www.tenforums.com/tutorials/5357-unblock-file-windows-10-a.html) them.