# Transcript Quality Control tool(editor)

A transcript editor for quality control. It plays your video next to the transcript, marks the word being spoken, and lets you click anywhere in the text and type.

It is one HTML file. Nothing is installed and nothing is uploaded: the video and the transcript stay in your browser.

## Start

1. Open `index.html` in a browser, or open the hosted page [https://zerodartz.github.io/transcript-qc-tool/](https://zerodartz.github.io/transcript-qc-tool/)
2. Drop in the video and the transcript, or use **Open video** and **Open transcript**.
3. Tool that can be used to create the initial transcript very fast thanks to local AI models on your own machine is here. [https://github.com/zerodartz/fast-transcriber-gui](https://github.com/zerodartz/fast-transcriber-gui)

**Transcript:** the text file DaVinci Resolve exports (`[start - end]`, `*Speaker*`, text), or an `.srt` file.
**Video:** MP4 (H.264), MOV, WebM, or an audio file. If you hear no sound, re-export the video with AAC audio.

## A fast QC pass

Do the bulk fixes first, then listen once.

1. **Line up.** Pause the video on the first words of the first block and press **Set from playhead**. Check that the highlight follows the voice.
2. **Remove what the video doesn't have.** Right-click a block to delete it, or every block above or below it.
3. **Name the speakers.** In the **Speakers** panel, type a name over `Speaker 1`. It changes in every block.
4. **Apply your saved fixes.** If you have saved corrections, they are offered when the transcript opens. Apply them before you start listening.
5. **Listen through once, a little fast.** Set the speed to 1.25× or 1.5×, press Space and read along with the highlight.
6. **Fix as you go.** Click the wrong word; the video pauses. Type the correction and press Esc; playback picks up just before the word.
7. **Batch anything that repeats.** The second time you see the same mistake, press ⌘F / Ctrl+F, use **Replace all** and tick **Remember this fix**. It is offered again on your next transcripts.
8. **Finish.** Press **Finish QC** for your time and edit counts, then **Export**.

## Keys

On a Mac, Alt is the Option key and Ctrl is ⌘.

| Key | What it does |
|---|---|
| Space | Play or pause, when the cursor is not in the text |
| Click a word | Pause, put the cursor there, park the video on that word |
| Esc | Leave the text; playback resumes if it was playing |
| Tab | In the text: hear the last 3 seconds again |
| Alt+K | Play or pause without leaving the text |
| Alt+J / Alt+L | Back or forward 3 seconds |
| Alt+, / Alt+. | Slower or faster |
| Alt+C | Capitalise or uncapitalise the word at the cursor |
| Enter | Split the block at the cursor |
| Backspace at the start of a block | Join it to the block above |
| Ctrl+F | Find and replace |
| Ctrl+Z, Ctrl+Shift+Z | Undo, redo |
| Ctrl+S | Save now |

## Fixing other things

- **Wrong speaker:** click the speaker name and pick another. If only part of a block is wrong, select that part and choose who said it.
- **Capitals:** select one or more words and press **Abc**, **abc** or **ABC**.
- **Wrong time:** the pencil next to a block's time opens its start and end. Pause the video at the right moment and press **Use video position**, or type the time.
- **Transcript out of step with the video:** pause on a block's first words, right-click that block and choose how to line up. **Keep the timecodes** leaves the transcript as it is. **Shift every timecode** rewrites all of them to match the video.

## Saving and exporting

- **Autosave:** every transcript is saved in the browser as you work, with its edits, your place, the timer and the counts. The page reopens the last one.
- **Projects:** lists every transcript you have worked on. Save any of them as a `.readback.json` file for backup or to move it to another browser.
- **Export:** readable Markdown or text for people to read, timecoded text in Resolve's layout, or `.srt` subtitles.
- **QC log:** every finished QC is added to a log that you can save as a CSV file.

## Good to know

- **Word timing is estimated.** The transcript only has a start and end time per block, so the highlighted word can run a little early or late in long blocks. Times created by splitting a block are estimates too.
- **Undo history is lost on reload.** Your edits are kept.
- **Saved work lives in this browser.** Clearing the browser's site data deletes it, and each site or local copy of the tool keeps its own. Save project files for anything you can't afford to lose.
- **The video is never saved.** Only its file name is remembered, so you choose the file again each time.
- **Fonts load from Google Fonts.** That is the only outside request. Offline, the tool uses system fonts.
