# VoiceCast

**VoiceCast** is a bridge between **voice commands** and **Hytale RootInteractions**, allowing mods and servers to create voice-activated spells, abilities, and interaction flows.

With VoiceCast, players can say a configured keyword or phrase, and the mod will trigger the corresponding `RootInteraction`.

---

## What VoiceCast does

VoiceCast lets you define **castables** in assets.

Each castable can contain:

- a `rootInteractionId`  
- one or more voice aliases / keywords  
- optional requirements, such as:
  - required item
  - consumed item

When a player says one of the configured aliases, VoiceCast recognizes it and executes the mapped interaction for that player.

In practice, this means you can build things like:

- voice-activated spells
- spoken abilities
- hands-free interaction systems
- custom roleplay or immersion-focused mechanics
- accessibility-friendly activation flows

---

## Who is this for?

### Modders

VoiceCast is designed for modders who want to connect spoken words to gameplay logic.

You define castables and connect them to existing `RootInteractions`, which means VoiceCast fits naturally into interaction-driven systems without requiring you to redesign your content around voice input.

### Server Owners

VoiceCast can also be used as a server-side feature for custom experiences, minigames, events, or roleplay servers.

Depending on the backend you choose, players can either use the native voice-chat integration or the optional web-based speech recognition flow.

---

## Backends

VoiceCast currently supports two backends:

### Native (Experimental)

Native mode listens directly to the in-game voice chat stream and performs offline speech-to-text using **Vosk**.

**Pros**
- no browser required
- works offline
- fully server-side recognition
- more consistent integration with the game

**Notes**
- currently experimental
- requires a Vosk model

### Web (Legacy / Optional)

Web mode uses a small web UI opened in the player’s browser. The browser captures microphone input and performs speech recognition through the **Web Speech API**.

**Pros**
- no speech model download required
- simple to test and set up

**Cons**
- requires opening a browser link
- depends on browser support and permissions
- less consistent than native mode

---

## Language support

Language support depends on the selected backend:

- **Native (Vosk):** depends on the installed Vosk model  
- **Web (Web Speech API):** depends on the browser and its speech recognition support

English is the default recommended starting point, but the system can be extended to other languages depending on the backend configuration.

---

## High-level flow

### Native mode

1. The player speaks through in-game voice chat  
2. VoiceCast reads the incoming audio packets  
3. Audio is decoded server-side and processed by Vosk  
4. The transcript is matched against configured aliases  
5. The linked `RootInteraction` is triggered

### Web mode

1. The player uses `/voicecast` to generate a private link  
2. The player opens the link in a browser  
3. The browser captures microphone input  
4. VoiceCast receives the transcript  
5. The transcript is matched against configured aliases  
6. The linked `RootInteraction` is triggered

---

## Wiki sections

### For Server Owners
- [Installation](Installation)
- [Native Setup](Native-Setup)
- [Web Setup](Web-Setup)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)

### For Modders
- [Creating Castables](Creating-Castables)
- [Asset Format Reference](Asset-Format-Reference)
- [RootInteraction Integration](RootInteraction-Integration)
- [Requirements and Item Consumption](Requirements-and-Item-Consumption)
- [Examples](Examples)

---

## Design goals

VoiceCast is built around a few simple ideas:

- keep voice activation easy to integrate
- stay compatible with interaction-driven content
- support both native and fallback web-based workflows
- remain lightweight and practical for real server use

---

## Current status

VoiceCast is actively evolving.

Current development is mainly focused on:

- improving native voice recognition quality
- improving alias matching and phrase handling
- expanding language support
- keeping web mode available as a fallback option

---

## Reporting issues

If you run into bugs or unexpected behavior, please include:

- your server version  
- whether you are using native or web mode  
- your VoiceCast configuration  
- relevant console logs  
- a sample castable config if possible

---

## Next step

If you are setting up VoiceCast for a server, start here: [Installation](Installation)  
If you are integrating VoiceCast into a mod, start here: [Creating Castables](Creating-Castables)