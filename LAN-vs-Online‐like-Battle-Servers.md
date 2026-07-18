# Compatibility

Age of Empires: Definitive Edition, Age of Empires II: Definitive Edition (except the macOS version), and Age of Empires III: Definitive Edition are the only games that support (and include) LAN Battle Servers, but all support Online-like ones.

# LAN vs Online-like Battle Servers

The Battle Servers handle the logic of the matches themselves (and part of the lobby logic), including observing. They
are included in each
game installation (AoE 1-3). Battle Servers are independent of the main server and can be hosted anywhere, including the same machine, 
as long as the server is configured properly.

## Should I use a `LAN` or `Online-like` Battle Server?

| Feature               | LAN                                              | Online-like                                       |
|-----------------------|--------------------------------------------------|---------------------------------------------------|
| Execution             | $\color{Green}{\textsf{Automatic (game)}}$       | $\color{Green}{\textsf{Automatic (Launcher on Host)}}$          |
| Discovery             | $\color{Green}{\textsf{Automatic (game)}}$       | $\color{Green}{\textsf{Automatic (Server)}}$        |
| Battle Server limit   | $\color{Yellow}{\textsf{1 per game}}$            | $\color{Green}{\textsf{None}}$                    |
| Latency               | $\color{Green}{\textsf{1-10ms}}$                 | $\color{Yellow}{\textsf{10-20ms}}$                |
| Observing             | $\color{Orange}{\textsf{Player observing only}}$ | $\color{Green}{\textsf{Full support}}$            | |
| Configurable          | $\color{Red}{\textsf{No}}$                       | $\color{Green}{\textsf{Yes, like ports..., etc}}$ |
| Can only host in self | $\color{Yellow}{\textsf{Yes}}$                   | $\color{Green}{\textsf{No}}$                      |

The LAN Battle Server is the easiest to use, but it has limitations. The Online-like Battle Server is more complex to
use, but it has more features and is more flexible.

*TL;DR: Use the LAN Battle Server unless it is not possible, you are having issues, or need to use proper observing.*
