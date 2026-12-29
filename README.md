# Finger Roll

**See which finger plays each note** in a Synthesia-style piano video. No sheet music needed. No install and no account.

**Open it:** https://mohammadkhan244.github.io/finger-roll/
Or download [`index.html`](index.html) and open it in a browser.

![Practice screen](screenshots/4-practice.png)

## Works on
| Device | Needs |
|---|---|
| iPad / iPhone | Safari on iPadOS / iOS **15 or later** (tested on iPadOS 17.7) |
| Computer | Current Chrome, Edge, Firefox or Safari (live capture works best in Chrome or Edge) |

The claude.ai version of this tool needs iPadOS 26.2+, so on older iPads use the GitHub link above.

---

## How to use it (about 5 minutes)

### 1a. On a computer: capture live (no recording)
In Chrome or Edge:
1. Paste the YouTube link and click **1. Open video**. Leave the video **paused at the very start**.
2. Click **2. Share the tab** and pick the YouTube tab. Finger Roll finds the keyboard and **starts reading on its own**, no extra button. (Only if it can't find the keyboard does it ask you to line it up and tap **▶ Start reading notes**.)
3. Press play on YouTube. When the video ends, Finger Roll **finishes on its own**, stops sharing the tab and opens the song. Ads are cut out automatically. (You can also tap **Stop and save** anytime.)

**Best view:** theater mode or full screen, with the mouse moved off the video so YouTube's controls hide. Any view works, but a bigger keyboard reads more accurately. Videos with real hands over the keys work too.

Then tap **Share** next to the song to save it as a file, and open that file on your iPad with **Import song file**. You can send song files to friends too, so they don't have to scan anything.

### 1b. On iPad: record the video
On iPad, open **Control Center → Screen Recording**, play the YouTube tutorial from start to finish, then stop.
- Record at **1× speed** for the best results. 2× works too; just tell Finger Roll on the next screen.
- Ads are skipped automatically, so you don't need to trim them.

Then tap **Choose video** and pick the recording. If you have a MIDI file for the song, tap **Choose MIDI file** instead. It's faster and more accurate.

![Home screen](screenshots/1-home.png)

### 2. Check the keyboard
Finger Roll **finds the keyboard and its size for you**: a red box around the keys, with a dot on every key. If the box is off, drag its edges onto the keys and pick the keyboard size.

**Videos that show only part of the keyboard:** Finger Roll can't know for sure which octave it is, so it guesses (around middle C) and labels every C on the keys (C2, C3, C4…, with middle C in purple). If the labels don't match the video, tap **◀ Octave** or **Octave ▶**. Already scanned a song in the wrong octave? Use **Octave −** / **Octave +** on the practice screen.

**Check it before you scan:** scrub to a moment when keys are pressed. Those keys get a **big red dot**, and the line under the video should read *Keyboard match 90%+*. If the pressed keys get no dot, move the box.

![Line up the keyboard](screenshots/2-line-up.png)

Tap **Find the notes**.

### 3. Wait for the scan
You'll see the progress and time left, plus a live view of what Finger Roll is reading: every key it sees as pressed gets a dot and its name, and the notes found so far scroll by underneath. If it's marking the wrong keys, cancel and adjust the box. Keep the tab open and the screen on. A 5-minute song takes about 2½ minutes on fast scan.

![Scanning](screenshots/3-scanning.png)

### 4. Practice
| To… | Do this |
|---|---|
| Play / pause | Tap anywhere on the notes, tap **Play**, or press the space bar |
| Slow down | Pick a speed (25%–100%). Each song remembers its speed, so you pick up where you left off |
| Come back to a spot | Tap **★ Bookmark**, type a name (like *Chorus*) and tap **Save name**. Tap it later to jump there. **Edit** renames or deletes them |
| See the sustain pedal | Songs from **MIDI files** show *Pedal down* / *Pedal up* lines and a **PEDAL DOWN** badge. Videos don't contain pedal information |
| Repeat a hard part | **Set A** at the start, **Set B** at the end, then **Loop on** |
| Practice one hand | **Left**, **Both** or **Right** |
| Fix a finger number | Pause, then tap the note to cycle through 1–5 |
| Hands reversed? | **Swap hands** |
| See more or fewer keys | **Zoom in** / **All 88 keys** |

**Finger numbers:** 1 = thumb, 2 = index, 3 = middle, 4 = ring, 5 = pinky. Blue = left hand, orange = right hand.

---

## How to practice with it
Finger Roll is built around the slow-to-fast repetition method that many piano teachers use: you get better at whatever you repeat, so only repeat it correctly.

1. **Pick one short section.** Bookmark where it starts, then **Set A**, **Set B**, **Loop on**.
2. **Start slow** (25–40%), one hand at a time, until you can play it right **10 times in a row**. A mistake restarts the count.
3. **Speed up 5–10%** and repeat until you reach 100%. Each song remembers its speed, so you pick up where you left off.
4. **Join sections**, then both hands, then the whole piece, again from slow to full speed.
5. **Listen to the piece** away from the piano too, and pick pieces slightly above your level to learn from.

Method based on [How To Learn Piano So Fast People Assume You're Naturally Gifted](https://www.youtube.com/watch?v=x0J9k9ZgiiE) (Evermont). It comes from a concert pianist's teaching experience, not from formal studies.

## Good to know
- Finger numbers are suggestions from a hand-span model, not a teacher's markings. Change any you disagree with.
- Songs are saved in your own browser on your own device. Nothing is uploaded anywhere.
- If a song shows very few notes, re-scan with **Careful scan (1×)**.

*The screenshots use a demo video.*
