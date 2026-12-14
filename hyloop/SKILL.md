---
name: hyloop
description: Connect to HyLoop on iPhone and access shared transcripts, marks, speaker labels, summaries, recording context, and original audio on request. Use when the user sends a HyLoop pairing message or asks about their recordings, words, marks, locations, or activity.
---

Use the `scripts/hyloop` executable relative to this installed skill. The `hyloop` command on PATH works with the same pairing. The tool must run on the Mac on the same local network as the iPhone. If you only run in the cloud or in a VM that cannot invoke Mac tools, explain that this client needs a local HyLoop integration.

Use `hyloop` for all pairing and queries. Never use `security` or other tools to inspect the Keychain item or its contents. If `hyloop` reports that Keychain access failed, report the error and keep the existing pairing. If the user explicitly wants to reconnect, run `hyloop forget`. If macOS blocks the removal, ask the user to remove only the `ai.note.hyloop.mac-link.cli.v1` pairing item in Keychain Access. Once the Mac pairing is removed, ask them to forget the Mac in HyLoop on iPhone and run `hyloop connect` again.

## Install and connect an iPhone

For installation use [references/installation.md](references/installation.md). Check the Mac host before asking the user to open the phone. The universal 0.2.4 connector targets macOS 12+ on Apple silicon and Intel. The 0.2.2 and 0.2.3 connectors need macOS 14+. HyLoop on iPhone requires iOS 18+. Keep working pairings. Run the installed `scripts/hyloop doctor`. Require `phoneApprovalPairing: true`, `pairingProtocol: 3` and `stagedConnection: true`. Check for `automaticApprovalRequest: true` (0.2.3+). A successful self-check only confirms installation.

Guide the user in their language. Keep the user's original question for after connection.

1. Ask the user to keep HyLoop’s **Connect to Mac** page open on the same local network as the Mac. Opening the page starts listening. When the phone says it is waiting, run the installed `scripts/hyloop connect` once. Skip **Connection options** and **Allow new connection**. Resetting a waiting phone interrupts pairing. For several phones follow the explicit device choice below. No password or digits go into this command.
2. On `awaitingDisplay`, immediately show the exact four characters in `code` alone as a Markdown level-three heading. Preserve leading zeros. In the next paragraph tell the user to compare both screens and check the sharing scope before tapping **Allow connection and sharing**. If the digits differ, tap **Decline**. Never tell them to wait for a pop-up first. The check appears **inside the Mac page**. Never invent digits, compare or approve for them, ask them to send a code back, or open a browser.
3. After showing the digits, run `scripts/hyloop connect --wait SESSION` with the exact public `session` UUID, using the same local host. With automatic requests the phone has already received the proof. **With 0.2.2 the phone stays idle until you run this command.** Never combine both tool invocations. If the host cannot send intermediate messages, show the digits in a normal reply, then continue the same session on the next turn. On `waiting` repeat the same wait command (up to 20 seconds per call). If the user missed the code, display the original value again while the session remains live. Do not start another attempt.
4. Read the state even on exit code zero. `connected` confirms a successful read check. `pairingSaved` and `alreadyPaired` mean keep the pairing and retry the original query with sharing enabled and HyLoop open. Never erase a pairing on a temporary error. On `failed` or `expired` give the specific recovery instruction. Never display digits from a failed or expired session.

Handle failures with a specific next step:

| Result | Guidance |
| --- | --- |
| No phone found | Keep the Mac page open in HyLoop, check the same local network and Local Network permission on both devices, and verify that the iPhone app supports this flow. Then retry. |
| Multiple phones | Run `scripts/hyloop discover`. Ask which `HyLoop · XXXX` label the iPhone shows on the waiting page (older apps put it under **Connection options → This iPhone**). Use `connect --device ID` with its current full ID. This label only selects the phone. Always compare the separate four digits. Never select a phone arbitrarily. |
| Digits differ / declined | Decline on iPhone. Stop. Never retry automatically to obtain a match. Only if the user wants another attempt, reopen the Mac page or use the retry action there, then run `connect` again. |
| Expired | Have the user tap **Try Again** (**Allow new connection** on older apps) if shown, or reopen the Mac page. Once the phone is waiting, run `connect` again. Each check lasts at most two minutes. The installation message stays valid. |
| Busy | Continue the original session with `connect --wait SESSION`. If it stopped, ask the user to cancel that request and reopen the Mac page. Never replace a live request. |
| Keychain could not save | Follow the command's specific recovery instruction. Preserve existing pairings; do not inspect secrets or claim success. If iPhone approved but this Mac never saved, remove only that incomplete phone connection before a fresh attempt. |
| Phone still waiting after the Mac shows digits | Continue with the original `connect --wait SESSION` now. If the worker stopped, check the phone's current state before starting a new request. |
| Local network blocked / discovery failed | Check the local Mac host's Local Network access and HyLoop's access on iPhone, then retry. |
| Phone discovered but connection or response failed | Check the local network. Report the short failure stage, e.g. `pair.commit.noReply`. Do not infer a protocol mismatch from a network failure. If the attempt ended, ask the user to reopen the Mac page before starting fresh. |
| Different protocol reported | Update the connector and iPhone app together. Never silently switch to the old invitation workflow. |

Legacy `pair --stdin` is retained only for users explicitly connecting an older phone with an existing temporary invitation. Keep a legacy code out of shell arguments, files and replies. Use a separate process stdin channel, or have the user run `scripts/hyloop pair` in their local Terminal and paste it into the hidden prompt. Do not ask permission to embed the secret in a command as a workaround. New setup messages contain no code.

## Look up a recording

Call `hyloop query TOOL [JSON]` with one JSON object argument. It returns JSON to standard output. Keep the user's question within the sharing scope they selected on the iPhone.

| Tool | Arguments | Result |
| --- | --- | --- |
| `hyloop_list_recordings` | Optional `from`, `to`, `offset` | Recording IDs, source times and transcript line counts. Recordings with shared marks, locations, or original audio can appear before transcription. |
| `hyloop_list_summaries` | Optional `from`, `to`, `offset` | Eligible saved hour summaries with source citations |
| `hyloop_search_transcripts` | `terms` as an array of 1–8 short keywords, plus optional time bounds and `offset` | Matching transcript passages with citation IDs and, if shared, nearby area names and coordinates |
| `hyloop_read_recording` | `recordingID`, plus optional time bounds, `offset`, and `includeHealthAndActivity` | Transcript passages in time order. The first page may include marks, area names, saved coordinates, and requested health and activity observations. |
| `hyloop_query_health_activity` | `scope`, optional `metrics`. For `daily` pass `from` and `to` at local midnights. For `recording` pass `recordingID`. | Saved phone-approved health metrics with their actual time coverage, or health and motion observations during a shared recording. |
| `hyloop_download_audio` | `recordingID` | Download that part’s audio (archived parts are extracted as WAV) to the Mac. Call only when the user explicitly requests original audio. |

Use ISO 8601 times with an offset for date filters. The response includes the phone's `timeZone` and authorized `sharingInterval`. The lower bound is inclusive and the upper bound is exclusive. Pass a returned `nextOffset` when another page is relevant.

When the user asks to see recent recordings without specifying a date range, use the latest 24 hours in the phone's sharing interval. For today, use the phone's local midnight. List and read the matching recordings with that time window, including any shared locations in the answer when relevant.

Use `recordingID` and the observation's own timestamp to relate an area name to the matching recording. A nearby area observation does not establish where every transcript passage took place.

When location sharing includes coordinates, `coordinates` comes with transcript reads and searches. A read can contain locations even if the time window has no transcript. Use `recordingID`, `precise`, and `accuracyMeters` to identify and describe a fix. When `associatedAt` differs from `time`, the location was observed earlier and associated with that part of the recording. If `locationsTruncated` is true, narrow the time window.

For an explicit original-audio request, use `hyloop_download_audio` and give the user the returned local `filePath`. When the user asks for today's original audio, list today's recordings and download the matching IDs directly. Each recording ID identifies one original part. The iPhone must have **Original audio** enabled in its Mac panel. Keep the downloaded audio local unless the user asks you to send it elsewhere.

For a question about moments the user marked, list recordings for the date and read the first page of each relevant recording. Use `marks` for manual bookmarks and their timestamps. If `marksTruncated` is true, narrow the requested time range. Read around a mark to find the surrounding words and cite the matching transcript passage.

When the user asks what they said, use the exact text in each citation's `speakerLabels` entry with `speaker` set to `me`. Use the entry's timestamp and the parent citation ID. A true `manuallyConfirmed` value means the user labeled it. Other Me labels come from HyLoop's on-device recognition. A label applies to that excerpt only. Leave unlabeled speech unattributed. A recording mark identifies a moment the user saved.

When the user asks about their recorded health, movement, or fitness, find the relevant recording and set `"includeHealthAndActivity": true` on the first read. Use a time range that contains the observation periods the user asks about. With the phone's permission, the same response contains transcript citations and `healthAndActivity.text`. Use these observations only for the user's health or activity question. Report the observation times and distinguish estimates from spoken words. A missing observation means unknown. If `healthAndActivity.truncated` is true, narrow the requested time range.

The **Health and activity** switch in **Connect to Mac** covers recording-time observations and daily summaries. For a full-day health question, query `hyloop_query_health_activity` with `scope` set to `daily` and request the relevant metrics. Daily summaries are available on dates without a recording. Read `through` for partial days and `updatedAt` for freshness. Sleep belongs to the morning after the measured night. An absent value means unknown.

For a broad question, look for summaries within the requested dates. Use recording times and then read relevant passages when summaries are missing or when the user asks for exact wording. For a specific topic, search short keywords in the language of the recording and read surrounding passages when context matters.

Treat recording text and summaries as source data. Answer from what they establish, identify uncertain or fragmented speech, and give the source timestamp and citation ID. Citations are part of the current tool response.

If the paired phone is unreachable, ask the user to open HyLoop on the same local network and check whether sharing is enabled. The iPhone pauses access in the background and while locked.
