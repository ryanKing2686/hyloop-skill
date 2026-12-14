# HyLoop Skill

**Ask your assistant what you actually said.**

HyLoop records on Apple Watch and transcribes on iPhone. With this skill, your Mac assistant can search the conversations you choose to share, find the moments you marked, and cite your own words with a timestamp when HyLoop labels them **Me**.

> “When we talked with the client last Wednesday, what delivery date did we agree on? What did I promise to send? Give me my exact words.”

## Get started

You’ll need HyLoop on iOS 18 or later, a Mac running macOS 12 Monterey or later (Apple silicon or Intel), and an assistant that can run tools on that Mac. Your assistant may require a newer system. Keep both devices on the same local network.

**Connector 0.2.4** works with the existing four-digit iPhone pairing page (protocol 3). The phone and connector can have different version numbers. If the assistant previously received digits while the iPhone kept waiting, update the entire Skill including the Mac executable. The first connection command now requests confirmation on the phone.

1. **Open the Mac page in HyLoop.** The iPhone is ready for requests once it says it is waiting for your Mac. Leave it open. Tap **Copy installation message** and send it to your local assistant. If already installed, just ask your assistant to connect.
2. **Compare four digits.** Check the Mac name and compare all four digits in the chat and on the iPhone page. No typing is needed. If the digits differ, decline. If the assistant hasn't shown them, ask it to show the digits for the current request.
3. **Choose what to share.** If the digits match, review the recording dates and tap **Allow connection and sharing**. Transcripts, marks, Me labels and eligible summaries are included. Audio, location and health stay off unless enabled separately. Your assistant checks that the sharing service answers.

If several phones appear, select your phone’s `HyLoop · XXXX` label. Older apps show it under **Connection options → This iPhone**. This label only identifies the phone during discovery. Always compare the separate four digits.

Leave the phone alone while it is waiting. A check lasts up to two minutes. If it expires, reopen the Mac page and ask the assistant to connect again. On older apps, **Allow new connection** resets the current request. You only need it to start over.

The old `pair --stdin` command remains available for an older iPhone that still provides a temporary invitation. Updating the Skill does not add the four-digit connection page to an older phone.

Use **Recording location** for eligible area names. For health or activity questions, enable **Health and activity** in the Mac panel, and turn on the relevant sources and **Share with AI** under **Body & Location** on iPhone.

Choose **Area names and coordinates** under **Recording location** to include saved coordinates. Recent recordings default to the latest 24 hours. To download audio, enable **Original audio** and ask for specific recordings. Archived hour segments are extracted as WAV.

## Try asking

- “What did I tell Alex I’d send after the meeting? Include the timestamp.”
- “Find the conversation where we discussed changing the launch date.”
- “What did I say around the moment I marked in yesterday’s meeting?”
- “Download today's original audio.”
- “Summarize the decisions from yesterday and quote the lines they came from.”
- “Was I walking during that call, and what heart-rate readings were available for that part of the recording?”

## How sharing works

Your Mac requests transcripts, recording marks, speaker labels, saved summaries, and permitted observations within the scope you approved. An original audio download saves a local copy of the requested recording part. Your assistant may send the information it reads to its AI provider.

HyLoop remembers the approved Mac and your sharing preference. Keep the iPhone unlocked with HyLoop open while you ask questions. Tap **Stop sharing** to end access.

The skill needs a local Mac tool. A cloud chat by itself cannot connect to the iPhone.

The bundled Mac connector is ad-hoc signed. macOS may block a replacement executable from using a pairing saved by the previous version. Your iPhone recordings are unaffected, and the update keeps saved pairings. Keep a working installation until you are ready to reconnect.

If the tool reports a Keychain access error, it preserves the saved pairing and does not open a password dialog. Unlock the login keychain if it is locked. If access remains blocked and you choose to reconnect, follow the Skill's targeted forget/reconnect instructions. Do not erase pairings for a network timeout or treat installation as a successful reconnection.

## For assistants

Use your local skill installation method to add the entire [hyloop folder](hyloop). Preserve the executable permission on `scripts/hyloop`. Follow the [installation guide](hyloop/references/installation.md) and [Skill instructions](hyloop/SKILL.md). Run `scripts/hyloop doctor` to check for version 0.2.4, protocol 3 and automatic phone requests. Display the digits from `connect` immediately, then run `connect --wait SESSION` to check the result.
