# Questions and Answers (QA)

## General

**Q**: Why I cannot join another lobby but can host my own?

**A**: Make sure the host's firewall is not blocking incoming connections.

**Q**: Why I receive an error when trying to host a lobby?

**A**: Make sure you are selecting "Use Local LAN server" option when creating the lobby.


**Q**: Can you provide the so-called "custom launcher" to run the game without requiring internet?

**A**: No, legal copyright laws don't allow me to do that as it also bypasses the need to have bought the game (and its DLC's) not just the offline requirement.

## Linux

**Q**: Why I cannot join another Linux lobby or host my own?

**A**: Make sure you are using the latest Proton Experimental configuring it in the game's properties on Steam.


**Q**: The server won't start with an error of unable to listen, how do I fix it?

**A**: Run `sudo setcap CAP_NET_BIND_SERVICE=+eip './server'` to give permissions to listen to 443 (HTTPS) port.


## macOS

**Q**: Why is there is not a macOS version of the launcher?


**A**: Steam Play/Proton which is needed to run AoE2:DE is not available since macOS Catalina (v10.15) - which is the project's minimum version due to using Go 1.22 (oldest supported version) and Steam no longer officially supports older versions than that. It's a dead-end unless you are a developer and want to adapt the launcher's code to work with an old Steam client and Go 1.20. However, it would be possible to run the game through Crossover (or Wine 9.17+ directly) without downgrading the compiler's or Steam client's version (PR are welcome ;).