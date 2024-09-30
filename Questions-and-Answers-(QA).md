## General

****Q**: Do the launcher modify any game files?**

**A**: No.

****Q**: Can using the launcher/server get me banned?**

**A**: If using the original binaries according to our ToU, it should'nt, but there are no guarantees.

****Q**: My antivirus detect some of the executables as virus, why?**

**A**: There are no viruses, some antivirus can falsely detect some files as virus, likely due to being programmed in the Go language. You may use [VirusTotal](https://virustotal.com) to check with multiple antivirus and see that the vast majority of Antiviruses do not flag it as a virus. If you are still not convinced, as this is an open-source project, you may review the code and build it yourself.

****Q**: What do all the binaries in server/launcher archives do?**

**A**: Look for the respective README.md files:
* [Launcher](https://github.com/luskaner/aoe2DELanServer/tree/main/launcher):
  * [Agent](https://github.com/luskaner/aoe2DELanServer/tree/main/launcher-agent).
  * [Config](https://github.com/luskaner/aoe2DELanServer/tree/main/launcher-config).
  * [Config-Admin](https://github.com/luskaner/aoe2DELanServer/tree/main/launcher-config-admin).
  * [Config-Admin-Agent](https://github.com/luskaner/aoe2DELanServer/tree/main/launcher-config-admin-agent).
* [Server](https://github.com/luskaner/aoe2DELanServer/tree/main/server):
  * [GenCert](https://github.com/luskaner/aoe2DELanServer/tree/main/server-genCert).

****Q**: I run `server` but the window quickly disappears, what is wrong?**

**A**: If you run `server` for the first time (and not via the `launcher`), it requires the server certificate. You may simply generate it by running `genCert` in `bin` directory.

****Q**: Why I cannot join another lobby but can host my own?**

**A**: Ensure the host's firewall is not blocking incoming connections.

****Q**: Why I can't see my friend's lobby?**

**A**: Make sure the lobby is set as public, then look for the previous question. If that does not fix it, make sure the lobby's filters match the lobby's configuration, have the same Data Mod installed (if any) and game version.

****Q**: Why do I receive an error when trying to host a lobby?**

**A**: Make sure you are selecting the "Use Local LAN server" option when creating the lobby.

****Q**: Every time I start the launcher I get an error and I'm told to run cleanup but it does not fix it, what can I do?**

**A**: Open the task manager and (if existing) kill the following processes:
* agent.
* config-admin-agent (*will require admin rights*).
* server.

****Q**: After a match ends, I can no longer create a new lobby or there are issues, why is that?**

**A**: When a user wants to gain an achievement, the server will not allow it (to disallow cheating) and that will cause issues unrelated to the launcher or server programs. The only solution is to restart the game (for the user with issues only). As a workaround, you may try not to gain achievements by, for example, allowing the use of 'cheats' in a lobby and every player using a harmless cheat at the start of the game as using cheats in-game will disable achievements altogether.

****Q**: Whenever a user connects to my server I get disconnected (or the reverse), why is that?**

**A**: If you are using a "Custom" launcher, make certain no user shares the same Steam User ID or set in the server's config file `GeneratePlatformUserId` to `true`.

****Q**: What do you mean with a "custom launcher"?**

**A**: A Steam emulator like [Goldberg](https://gitlab.com/Mr_Goldberg/goldberg_emulator) that enables you to play without having connectivity to the Steam server. This might not be sufficient to play without internet as the game has additional checks in place.

****Q**: Can you provide the so-called "custom launcher" to run the game without requiring the internet?**

**A**: No, legal copyright laws don't allow me to do that as it also bypasses the need to have bought the game (and its DLC's) not just the offline requirement.

****Q**: Which are the compatible versions regarding the server and launcher?**

Versions below v1.2 (1.0 to 1.1) require the same *minor* version for both the launcher and server. Versions at or above v1.2 for both launcher and server work with any combination of versions.

*Note: using an older and mismatching version is not supported nor recommended.*

## Linux

****Q**: Why can I not join another Linux lobby or host my own?**

**A**: Make sure you are using the latest Proton Experimental configuring it in the game's properties on Steam.


****Q**: The server won't start with an error of unable to listen, how do I fix it?**

**A**: Run `sudo setcap CAP_NET_BIND_SERVICE=+eip './server'` to give permissions to listen to the 443 (HTTPS) port.

****Q**: I run `server` but nothing happens, what is wrong?**

**A**: If you run `server` through the file explorer, it will run in the background without a window. If you want to see the output either run `server.sh` or run `server` through a terminal.

****Q**: I'm using the *arm64* version of the launcher but I cannot play through Steam, why?**

**A**: Since the game is actually *x86-64*, a compatibility is layer is needed to run on *arm64* machines. Steam is working on it and is likely it will work soon *-ish*. I'm providing an *arm64* variant just in anticipation for this compatibility to happen. So, in the mean time, you might have some luck tinkering with a CPU emulation layer like [Box64](https://github.com/ptitSeb/box64).


## macOS

****Q**: Why is there no MacOS version of the launcher?**


**A**: Steam Play/Proton which is needed to run AoE2:DE is not available since macOS Catalina (v10.15) - which is the project's minimum version due to using Go 1.22 (the oldest supported version) and Steam no longer officially supports older versions than that. However, it might be possible to run the game through Wine (9.17+) or any software based off it like Crossover, Porting Kit... without downgrading the compiler's or Steam client's version (PR's are welcome ;).

## Other

****Q**: Why is there no Xbox console version of the launcher?**

**A**: The Xbox console is a locked down system which does not allow any of system/folder configurations changed required by the launcher. The minimum being resolving the aoe-api.worldsedgelink.com host to the LAN server (which could be worked around by using a local and custom DNS server), and installing a CA certificate which is not possible at all.