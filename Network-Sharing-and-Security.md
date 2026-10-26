FrameDeck runs a small web server on your computer (port **47820**, or the next free port) so display windows, tablets, phones, NZXT CAM and kiosks can load your screens.

## Network sharing

- **Off (default):** only this computer can reach FrameDeck.
- **On** (**Settings → Share displays on my network**): phones, tablets and other computers on your network can open display links.

Even with sharing on:

- The **editor** and everything that changes settings work only from the computer FrameDeck runs on. Other devices can view screens, not edit them.
- Requests from other devices can only fetch **public** internet addresses, so a shared display can't be used to probe your network. Widgets on this computer can still reach local services (for example Home Assistant or a Pi).
- FrameDeck only answers to its own addresses (`localhost`, IP addresses, or this computer's name), so a website can't trick your browser into talking to it ("DNS rebinding").

While sharing is on, anyone on your network can see your screens' layouts and settings, for example a calendar link you added. Use it on networks you trust (home, not café Wi-Fi).

## Custom widgets

Widgets you write or import run in a sandbox and can't touch your layouts or files. They can load data from the internet and your local network, so only import widgets from people you trust.

## Your data

Layouts, uploaded pictures and videos, and your supporter key are stored in FrameDeck's data folder (**Help → Open Data Folder**) and never leave your computer. FrameDeck contacts only the services your widgets use: Open-Meteo (weather, air quality, city search), Hacker News, CoinGecko, ESPN (scores), and any feed or calendar address you enter.

## Reporting a security problem

Please don't open a public issue. Use GitHub's [private vulnerability reporting](https://github.com/Asmo7791/framedeck/security/advisories/new).
