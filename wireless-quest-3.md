---
title: Wireless Quest 3 PCVR
description: How I set up a dedicated Quest 3 network and fixed Windows Internet Connection Sharing after reboot.
permalink: /wireless-quest-3.html
---

# Wireless Quest 3 PCVR

[Back to the rig overview](./)

The headset has no USB or Link cable to the PC. The one wired hop is between the PC and the access point. This layout is for a PC that already gets internet over home Wi-Fi and has a free Ethernet port.

```mermaid
flowchart LR
    home["Home Wi-Fi"] -->|Internet| pc["Windows PC"]
    pc -->|Ethernet| nest["Nest Wifi Pro<br/>(bridge mode)"]
    nest -->|Dedicated Wi-Fi| quest["Quest 3<br/>(Virtual Desktop)"]
```

The Virtual Desktop stream starts at the PC and travels through the Nest to the headset. Home Wi-Fi supplies internet access.

## Choose the Wi-Fi link

**For this rig, use a dedicated access point near the seat, wired to the PC.** This is the layout used in the original troubleshooting: home Wi-Fi is the PC’s internet connection, and the dedicated Nest handles the headset’s local VR stream. A dedicated access point keeps that Wi-Fi link from competing with other devices connected to it, but it doesn’t eliminate interference from nearby networks or guarantee a spike-free stream.

[Virtual Desktop’s published baseline](https://www.vrdesktop.net/) is a PC wired to a 5 GHz Wi-Fi router. An existing router can work if the PC is wired to it and the headset’s stream stays stable while the household is using the network. A strong signal alone isn’t enough. If you see recurring network latency spikes or dropped frames on shared Wi-Fi, try a nearby dedicated access point.

**Try 6 GHz if both devices support it and the access point is nearby.** It can be less congested, but it isn’t required, and a stable 5 GHz link is preferable to an unstable 6 GHz one. The [Quest 3](https://developers.meta.com/vr/resources/compare-devices/) and [Nest Wifi Pro](https://support.google.com/googlehome/answer/6280668) both support Wi-Fi 6E. The Nest [uses the same network name across bands](https://support.google.com/googlehome/answer/6293481), and the headset chooses which band to join. Don’t assume a dedicated Wi-Fi name means 6 GHz. The original troubleshooting confirmed the dedicated network layout and recovery after reboot, not which band the headset used.

## Set up the dedicated link

1. Leave the Windows PC connected to home Wi-Fi. Connect its physical Ethernet port to a single [Nest Wifi Pro](https://store.google.com/us/product/nest_wifi_pro).
2. Set the Nest up as a standalone access point in [bridge mode](https://support.google.com/googlehome/answer/6240987), using a separate Wi-Fi name. Google supports bridge mode on a single Nest device, not on the primary unit of a multi-unit mesh. This is a separate access point, not a change to the main home router.
3. On the PC, press **Win + R**, enter `ncpa.cpl`, and open **Properties → Sharing** on the **Wi-Fi** adapter, which is the internet source. Enable **Allow other network users to connect through this computer’s Internet connection**. Select the **physical Ethernet** adapter going to the Nest, not a VPN or virtual adapter. This is Internet Connection Sharing, not a Windows network bridge.
4. On the Quest 3, join the Nest’s Wi-Fi. Check that a website loads in the headset. In this setup, Windows supplied addresses on the `192.168.137.x` network and used `192.168.137.1` on the Ethernet side. The headset needs its own address, not the PC’s.
5. Install the [Virtual Desktop Quest app and Windows Streamer](https://www.vrdesktop.net/). Sign in or pair as prompted, connect to the PC from the headset, and launch a VR title. Test the stream where you actually sit, then restart the PC and repeat both the browser and streaming checks.

## If it works until you restart the PC

**What happened here:** On Windows 11 26H2 build 26300.9974, both the Quest 3 and a MacBook lost internet on the Nest’s Wi-Fi after a reboot. The Nest appeared up, but DHCP and DNS were not coming up on the Ethernet side. The right adapters still appeared selected in Windows. Restarting the `SharedAccess` service alone didn’t help. Turning off Hyper-V didn’t fix it on its own; it was still off during the eventual successful test.

**What worked here:**

1. Reapply the same ICS pair: **Wi-Fi → physical Ethernet**. This restored service temporarily.
2. If the failure repeats after a restart, and only if you’re comfortable editing the registry, open **Registry Editor** as an administrator. Export this key as a backup before making any change:
   `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\SharedAccess`
3. In that key, add a **DWORD (32-bit)** named `EnableRebootPersistConnection` with value `1`. The value was absent on this PC. If it already exists on yours, record its old value first. Leave unrelated values alone.
4. The ICS service was already set to **Automatic (Delayed Start)** and was left unchanged. No scheduled task was added. Reboot and check the PC’s Wi-Fi, the headset’s internet, and the Virtual Desktop stream separately.

DHCP and DNS came back after one confirmed reboot. That’s a result from this machine, not a guarantee for other Windows 11 builds. [Microsoft’s article on the registry value](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/ics-not-work-after-computer-or-service-restart) applies to Windows 10 version 1709. If your setup works, don’t change the registry. To undo this change, remove only the value you added or restore its prior value, then restart.

<script type="module">
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11.12.2/dist/mermaid.esm.min.mjs";
  mermaid.initialize({ startOnLoad: false });
  const blocks = document.querySelectorAll("pre code.language-mermaid, .language-mermaid pre code");
  for (const [index, block] of blocks.entries()) {
    const source = block.textContent;
    const figure = document.createElement("figure");
    figure.style.cssText = "margin: 1em auto; text-align: center";
    block.closest("pre").after(figure);
    let direction;
    const observer = new ResizeObserver(async ([entry]) => {
      const next = entry.contentRect.width < 800 ? "TD" : "LR";
      if (next === direction) return;
      direction = next;
      const { svg } = await mermaid.render("questDiagram" + index + next,
        source.replace("flowchart LR", "flowchart " + next));
      if (direction !== next) return;
      figure.innerHTML = svg;
      block.closest("pre").hidden = true;
    });
    observer.observe(figure);
  }
</script>
