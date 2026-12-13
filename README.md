<h1 align="center">Waves Smack Attack - Web Traffic Filtering for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3fb950?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Waves Smack Attack - request monitoring, suspicious source blocking, web server defense</i></p>

<p align="center"><img src="./assets/cover.png" alt="Waves Smack Attack on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🪟 Launch the Installer</h2>

<p align="center">
  <a href="https://lawrencedev2001.github.io/waves-smack-attack/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A request monitor and traffic filter that blocks suspicious sources before they hit your web server.
* Point it at a site, set a threshold, and watch live request sources fill the list.
* Blocked sources are dropped at the gate and logged, so your server sees only clean traffic.

## First 3 clicks

1. Click **Add Site** and type the domain or IP you want to protect.
2. Click **Start Monitoring** to begin counting incoming requests by source.
3. Click **Block** next to any source in the list to drop its traffic immediately.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | Add a new site profile |
| Ctrl+S | Save current filter rules |
| Ctrl+B | Block the selected source |
| Ctrl+U | Unblock the selected source |
| Ctrl+M | Start or stop monitoring |
| Ctrl+L | Toggle the live request log |
| Ctrl+F | Filter the source list |
| Ctrl+E | Export the block log |
| F5 | Refresh the source list |
| Esc | Close the active dialog |

## Next steps

* **Customize block thresholds** - Adjust request limits per site so normal bursts are not flagged.
* **Set up a second profile** - Add another site profile and give it its own rules and log.
* **Review block logs** - Read the exported log to confirm which sources were dropped and why.

## FAQ
​
### Does blocking a source affect other sites on the same server?
No. Blocks apply to the site profile you have selected, so other profiles keep their own source rules.

### Can I undo a block after a source is dropped?
Yes. Select the source in the list and press Ctrl+U, or click Unblock to restore its traffic.
​
### Where do block logs go after export?
Press Ctrl+E and choose a folder. The log is written as a plain file you can open in any text editor.

## Notes

Waves Smack Attack is a product of Waves. All trademarks and product names belong to their respective owners. This page is an unofficial quick-start guide and is not affiliated with or endorsed by Waves.

<!-- m:b1163129e7 -->

