# KitRobin · WhatsApp export field guide

[![NoLogin Verified](https://nologin.tools/badges/flat.svg)](https://nologin.tools/badge/kitrobin-com "Verified by NoLoginTools.org")

[Open the chat viewer](https://kitrobin.com/whatsapp-chat-viewer.html) · [Create a searchable PDF](https://kitrobin.com/) · [Listen to a fictional example](https://kitrobin.com/example/voice-pack.html)

This repository contains the public user guide for KitRobin. Use the viewer to find messages, check voice notes in their original context and save the parts you need. Reading, search, playback and text PDF export work without an account.

## Try it without sharing a conversation

1. Open the [viewer](https://kitrobin.com/whatsapp-chat-viewer.html). A fictional conversation called **Project Aurora** is already on the page.
2. Search for `delivery`. There are two matches, one in a transcript and one in a written message.
3. Select **Voice notes**. The remaining match is James’s message at 10:17. Play it to check the last word against the transcript.
4. Open the [finished example](https://kitrobin.com/example/voice-pack.html). Download the sample HTML, disconnect and open the downloaded file in a compatible browser to try offline playback.

## Three free ways to work with an export

Each tool runs in your browser. Select **Try a sample** to check the result with fictional data before opening your own export.

### Save the original voice notes in order

1. Export a single WhatsApp chat with media and keep the ZIP intact.
2. Open the [voice note extractor](https://kitrobin.com/extract-whatsapp-voice-notes.html). Choose the ZIP and check the date order if prompted.
3. Select **Download audio ZIP**. Sort by filename to follow the conversation. The sample produces `00002_2026-05-12_10-17.opus`. The first five digits are the message number.

Each matched recording is saved once in its original format. Missing files and duplicate filenames are skipped. The ZIP excludes the chat text, but voices can still identify people.

### Count messages by sender

Open the [WhatsApp chat analyzer](https://kitrobin.com/whatsapp-chat-analyzer.html) with a TXT or ZIP. Compare the number of messages, distinct sender labels and active days. The sample has four messages from three senders. The Audio column counts references in the text, including recordings that may be absent from the ZIP.

### Filter messages in Excel

Open the [WhatsApp to Excel converter](https://kitrobin.com/whatsapp-chat-to-excel.html), check the first rows and select **Download Excel workbook**. In the sample, filter **Media status** to `matched` to find James’s 10:17 recording. The workbook lists filenames and keeps messages as text. It does not embed audio.

## Choose the right export

| What you have | What you can do |
| --- | --- |
| An exported TXT | Search text, filter by date and print a PDF. An audio filename by itself contains no sound. |
| A ZIP with the chat TXT and recordings | Keep it intact. Search by sender, phrase, date or recording filename. Play matching clips and check the transcript. |
| A phone backup or screenshot | Use WhatsApp’s **Export chat** option for one conversation first. See the [Android and iPhone instructions](https://kitrobin.com/guide.html). |

Search highlights a result while keeping the surrounding conversation visible. **Date selection controls what gets exported.** Check the date order and the first and last messages before saving. Replacing sender labels does not remove names typed in a message or spoken in a recording.

## Where did the audio go?

- **Missing recording** — Check whether the exact OPUS filename in the text is present in the ZIP. Export again with media if it is missing.
- **Duplicate name** — Two files can have the same name in different folders. KitRobin flags the mismatch instead of guessing which person spoke.
- **No sound in the PDF** — The PDF includes text and reviewed transcripts. Playable audio is stored in a separate HTML file. See the [voice note guide](https://kitrobin.com/voice.html).

## Privacy, limits and cost

Chat files and transcripts are processed in your browser. The first automatic transcription downloads about 71 MB of software and model data. Use only conversations you have permission to process. Keep the original export and any downloaded copies private. Please never post chats, recordings or payment details to GitHub.

The text PDF and the first matching transcription are free. The optional Voice Pack costs US$5.99 plus applicable tax for one export in the same browser for 24 hours. It enables batch transcription and offline HTML with playable audio. Check [file limits and pricing](https://kitrobin.com/pricing.html) and the [privacy policy](https://kitrobin.com/privacy.html) before using your own chat.

[Português](https://kitrobin.com/pt-br/conversa-whatsapp-pdf.html) · [Italiano](https://kitrobin.com/it/chat-whatsapp-pdf.html) · [Español](https://kitrobin.com/es/chat-whatsapp-pdf.html)

KitRobin is an independent tool and is not affiliated with WhatsApp or Meta.
