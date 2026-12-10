# Keystroke Ear

Record how each key on your keyboard sounds, then let the app guess what you type from the sound alone.

**[Live demo →](https://sarbull.github.io/keystroke-ear/keystroke-ear.html)**

Keystroke Ear is a single HTML file with no dependencies and no build step. It listens through your microphone, saves the click of every key you press together with the key's name, and then uses those recordings to recognise keys by ear.

## Run it

The microphone only works in a secure context, so open the page one of these ways:

- **Chrome:** open `keystroke-ear.html` directly from disk.
- **Any browser, locally:** serve the folder and open `http://localhost:8765/keystroke-ear.html`.

  ```bash
  python3 -m http.server 8765
  ```

- **Online:** open the [live demo](https://sarbull.github.io/keystroke-ear/keystroke-ear.html), served by GitHub Pages over HTTPS.

Safari may block the microphone for files opened directly from disk. Use the local server instead.

## Use it

1. **Start the microphone** and allow access. A quiet room and a mic in a fixed position work best.
2. **Record:** press each key 10–20 times, one at a time, with similar force. The on-screen keyboard fills in as keys collect recordings, and each key shows its count.
3. **Guess:** switch modes and type. For every key the app shows its best guess from the sound only, its top three candidates with confidence, and then the key you actually pressed. A strip compares what it heard with what you typed, and it keeps an accuracy score and a streak.

Other controls:

- **Learn as I type** (Guess mode, on by default) saves each guessed keystroke with its real key, so the model keeps improving.
- **Self-test** in Record mode guesses every saved recording using all the others. Use it to see how well recognition will work before you switch to Guess.
- Click a key on the on-screen keyboard to list only its recordings. From there you can play back or delete them.
- **Try a simulated keyboard** gives every key its own synthetic click, so you can see the whole flow without a microphone. Simulated and microphone recordings are kept apart.
- **Export / Import** saves recordings as a JSON file and loads them back.

While the app is listening it captures every key you press. Click **Stop microphone** to type normally again.

## How it works

1. **Capture.** An `AnalyserNode` keeps the last ~0.7 s of audio. About 280 ms after each `keydown`, the app takes that buffer and looks for the click near the moment of the key event.
2. **Find the click.** It measures energy in 1 ms steps and finds the loudest point in a search window. Then it steps back to where the click starts. The delay between key events and their sounds is measured continuously, and the window narrows once that delay is known. When keys are pressed close together, each window is cut off halfway to the neighbouring key.
3. **Features.** From the start of the click it takes:
   - the spectra of two back-to-back ~21 ms windows, each summarised in 32 log-spaced bands from 150 Hz to 18 kHz;
   - a 60 ms loudness envelope in 5 ms steps;
   - the overall level.

   Spectra are stored relative to their own average, so how hard you press matters less than the shape of the sound.
4. **Classify.** Features are standardised across your recordings. A weighted k-nearest-neighbour search (k = 5) then votes on the key and reports each candidate's share as its confidence.

The last-keystroke panel draws the captured waveform with the two analysis windows shaded, plus the spectrum the classifier compares.

## Accuracy

The simulated keyboard is easy: every key gets clearly different resonances, and it scores close to 100%. Real keyboards are much harder. Large keys such as space, enter, backspace and shift usually sound distinct, while neighbouring letter keys are often confused. Results depend on the keyboard, the microphone and its placement, background noise, and how consistently you type. More recordings per key help the most.

## Privacy

Audio never leaves the page. Recordings are stored in your browser's IndexedDB and are removed when you clear them or clear the site's data. Export is the only way they leave the browser, and only as a file you save yourself.

## Export format

```jsonc
{
  "app": "keystroke-ear",
  "v": 1,
  "samples": [
    { "code": "KeyA", "src": "mic", "sr": 48000, "t": 1765380000000, "feat": [/* 77 numbers */], "clip": "<base64 16-bit PCM>" }
  ]
}
```

`code` is the browser's `KeyboardEvent.code`. `clip` is 200 ms of mono audio starting 20 ms before the click.
