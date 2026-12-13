# Screen sharing

Screen sharing for React Native development.

Show your simulator or emulator to anyone with a browser: your own phone, a teammate, a client. They don't need to install Sidekito.

<p align="center"><a href="../features/images/screen-sharing.mp4"><img src="../features/images/screen-sharing-poster.webp" alt="Play the video: a simulator on the Mac and the same screen shared to a browser" width="640"></a></p>

<p align="center"><sub>Left: the simulator. Right: the same screen in a browser. <a href="../features/images/screen-sharing.mp4">Watch the video</a></sub></p>

**On this page:** [Start](#1-start-a-share) · [Options](#2-pick-your-options) · [Wi-Fi or internet](#3-share-over-wi-fi-or-the-internet) · [Open the link](#4-open-the-link) · [Control](#5-hand-over-control) · [Agent](#6-let-your-agent-share-it)

---

## 1. Start a share

Click the share button at the top of the **Sidekito** window, then **Start sharing**. You get a link and a QR code.

<table align="center">
<tr>
<td align="center" valign="top"><img src="../features/images/screen-sharing-start.webp" alt="The share button and the Start sharing button highlighted in the share dialog" width="360"></td>
<td align="center" valign="top"><img src="../features/images/screen-sharing-live.webp" alt="A running share with its link, QR code, PIN and Stop sharing button" width="375"></td>
</tr>
<tr>
<td align="center"><sub>Before: pick the quality and start</sub></td>
<td align="center"><sub>After: send the link, or scan the code</sub></td>
</tr>
</table>

Not sure about **Quality**? Stay on **Balanced**, and switch to **Light** if your Wi-Fi is busy.

> [!WARNING]
> Whoever has the link sees your screen, real data included. Ask for a PIN if it might get passed around.

## 2. Pick your options

The defaults are fine for a quick look. Open **Options** to change them.

<p align="center"><img src="../features/images/screen-sharing-options.webp" alt="The share options: viewer quality, PIN, control without asking and how long the link works" width="420"></p>

- **Choose frame rate and quality:** viewers set these themselves (iOS simulators)
- **Ask for a PIN:** the link alone shows nothing
- **Control without asking:** turn it off if you want to approve each viewer first
- **Link works for:** anything from 5 minutes to 8 hours

## 3. Share over Wi-Fi or the internet

<p align="center"><img src="../features/images/screen-sharing-reach.webp" alt="The Reach choice between this network and the internet, and the tunnel to go through" width="420"></p>

**This network** is for people on your Wi-Fi. There's nothing to set up.

**Internet** is for everyone else. It goes through a tunnel, which you set up once in **Sidekito → Sharing → Tunnel & agents**:

| Tunnel | What you need |
| --- | --- |
| **ngrok** | ngrok, installed and signed in |
| **Tailscale** ⭐ Recommended | Tailscale, installed and signed in. Open to anyone, or only your own devices |
| **Custom** | Your own tunnel command and its public address, such as Cloudflare Tunnel |

Click **Test the tunnel** to make sure it works.

<p align="center"><img src="../features/images/screen-sharing-settings.webp" alt="The Tunnel & agents settings, with the tunnel choice and Let AI agents start a share highlighted" width="640"></p>

## 4. Open the link

Scan the QR code with your phone, or send the link to someone. If there's a PIN, send that too.

From the browser, they can:

- **Watch** the screen
- **Request control** to tap and type, one person at a time
- **Report issue** to send you a screenshot and a note

> [!NOTE]
> On your own network, an emulator's link may say "not private" the first time. That's expected: Sidekito made the certificate itself.

## 5. Hand over control

When someone asks to use the device, click **Allow**. Now they can tap, swipe and type from their browser.

<table align="center">
<tr>
<td align="center" valign="top"><img src="../features/images/screen-sharing-allow.webp" alt="A viewer asking for control, with the Allow button highlighted" width="400"></td>
<td align="center" valign="top"><img src="../features/images/screen-sharing-viewer.webp" alt="The shared device as the viewer sees it in a browser" width="224"></td>
</tr>
<tr>
<td align="center"><sub>On your Mac: allow the request</sub></td>
<td align="center"><sub>In their browser: the live device</sub></td>
</tr>
</table>

You're still in charge. **Take back** control whenever you like, or **Stop sharing** to end the link.

Issues people report land in the **Issues** tool. Ask your agent to fetch one by its number, fix it, then mark it fixed.

## 6. Let your agent share it

Away from your Mac? Your agent can start the share and send you the link.

1. Turn on **Let AI agents start a share** in **Tunnel & agents**
2. Keep the [MCP server](../features/agent.md#connect-an-agent) on, and not in **Read only** mode
3. Ask:

> Use Sidekito MCP to share the simulator and send me the link.

### An idea on an evening walk

I love an evening walk, and that's usually when an idea pops into my head. I don't wait until I'm back at my desk:

1. I open the Claude app on my phone and join the Claude Code session on my Mac with [Remote Control](https://code.claude.com/docs/en/remote-control)
2. I ask: *"Use Sidekito MCP to share the simulator and let me control it. Send me the link."*
3. I open the link, type the PIN, and there's my app
4. I describe the idea. Claude changes the code and the app updates while I watch
5. I try it, say what's off, and we go again

By the time I'm home, the idea is already working.

> [!TIP]
> Before you head out, leave your Mac awake with Sidekito, Metro, the simulator and your Claude Code session running. And set up a [tunnel](#3-share-over-wi-fi-or-the-internet), so the link works away from home.

[← All tools](../../README.md#nb-all)
