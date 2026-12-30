# Building Norsia.GG
![Building Norsia.GG · Windows and Android](./pairing.png)

## What happens after the phone reads the QR code?

*By Staffi Aleria · Written with AI assistance using the project documentation and released app interface.*

There is a moment in the [Norsia.GG](https://norsia.pages.dev/en/projects/norsia-gg/) setup flow when the phone has read a QR code and the computer still has no connected phone. A user can do everything the camera asked of them and still be stuck. That gap is where I’d start a technical tour of the app.

The League of Legends client runs on the PC. A player waiting for a match can take a phone into another room. Dividing the work sounds simple until you have to explain why the two screens can’t see each other.

## Three checkpoints in a single pairing

On Windows the player opens the client, then turns on the mobile connection in the phone settings. On Android the player selects **QR ile Bağlan**. The last check happens back on the computer, where the phone’s name should appear in the device list.

Each checkpoint tells us something different.

| Observation | What it establishes | Next useful check |
| --- | --- | --- |
| Windows is waiting for a local network | The desktop hasn’t found a usable local connection | Check the Ethernet cable or Wi-Fi connection on the PC |
| The camera won’t recognise the code | The scan is incomplete | Enlarge the code and keep its white border in frame |
| Android read the code but the desktop lists no phone | The scan worked. End-to-end pairing is still unconfirmed | Check whether the phone is on guest Wi-Fi and the desktop app is still open |
| The phone name appears on the PC | The desktop recognises the device | Reopen the apps and check whether the pairing survives |

A wired PC and a phone on Wi-Fi can share a local network. The more revealing question is whether devices on those two connections can communicate. A guest network can give the phone internet access while isolating it from the PC.

That distinction changes a support conversation. Instead of asking for a screenshot of the QR code, I can ask which row above matches the user’s screen. The answer is usually more useful, and the pairing code stays private.

## What belongs on the desktop?

A ready check is time-sensitive. A clip is something I want to inspect later. In the Windows app, automatic recording starts off on a fresh installation. A player can enable it, choose events and check a five-second recording before relying on it in a match.

![Windows clip settings with a five-second test recording](https://norsia.pages.dev/norsia-clips.webp)

There are two separate checks here too. Can the app make a recording? And did the player choose the right events to record? The five-second test answers the first question. To answer the second I need to look at the event toggles and the clip produced in an actual session.

## A small test worth repeating

For the next build, I’d run the same pairing flow twice. First use a PC connected by Ethernet and a phone on the same home network. Then put the phone on guest Wi-Fi. Record the exact message shown on each device and whether the phone appears in the PC list. Network configurations vary, so I would record the result for each network.

The [release repository and setup instructions](https://github.com/Staffi13/Norsia-GG) are public. The application implementation is private. Norsia.GG isn’t endorsed by Riot Games and doesn’t reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc. This article covers local pairing and recording. Compatibility with Riot policies has not been confirmed.

When you pair two devices, which screen do you look at first for confirmation?
