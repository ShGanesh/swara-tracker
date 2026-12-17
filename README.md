# Swara Practice

A browser-based practice tool for Carnatic vocal music (potentially flute or violin too). It plays a tanpura drone (may need tweaks), listens through your microphone and shows your pitch live against the swaras of your chosen Sa. The goal is to build two basics: **holding a note steadily** and **precise intonation**.

Everything runs in the browser and is a single `index.html` file, with no install, account or server. Audio stays on your device; nothing is recorded or uploaded.

## Features

- **Tanpura.** It is generated in the browser rather than played from a recording: Pa/Ma/Ni–Sa–Sa–low Sa. You can set the first string, rhythm, cycle length, jawari (buzz), brightness, reverb and the balance between Pa and Sa.
- **Live pitch graph.** Your pitch scrolls past horizontal lines for every swara. Sa and Pa are highlighted, and the line colour shows how close you are: green inside the in-tune zone, amber within ±25¢, red further off.
- **Needle meter.** Shows the nearest note and how far off you are, in cents.
- **Just intonation** by default (Pa = 3/2, Ga3 = 5/4, …), with an equal-temperament option.
- **Notation.** Western (C, D♯…), Carnatic (S, R1, G2…) or both.
- **Holding a note.** For each sustained note: duration, average offset, wobble (standard deviation), time in zone and your in-tune streak.
- **Target-note practice.** Pick a swara and a hold goal. Each attempt is scored on time to settle, wobble, drift (cents per second) and time in zone. You can play the target note first to hear it.
- **Range.** The lowest and highest notes you've held steadily, remembered separately for each instrument.
- **Instruments.** Voice, natural flute and violin. For flute and violin the lowest detected pitch follows your Sa, which stops octave errors.
- **Focus mode.** A full-screen graph for practice. Keyboard shortcuts: **Space** tanpura, **M** microphone, **F** focus.

## Use it

1. **Wear headphones.** Otherwise the mic hears the tanpura too.
2. Set **Root Sa**: note, octave and fine tune.
3. Press **Start tanpura**, then **Start listening**, and allow microphone access.
4. If the level bar turns green when you're silent, raise the **Noise gate**.

Works in current Chrome, Edge and Firefox on desktop and Android. Safari should work, but I haven't tested it.

## Run locally

Browsers allow microphone access only on `https://` pages or on `localhost`, so open the file through a local server as such:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## How it works

- **Pitch detection.** The [YIN algorithm](http://audition.ens.fr/adc/pdf/2002_JASA_YIN.pdf) runs on the microphone signal about 60 times a second, using the Web Audio API.
  - Voice is analysed at half the sample rate, which makes detection cheaper.
  - A median filter and light smoothing steady the readings.
  - An octave guard ignores brief ×2 or ×½ jumps caused by harmonics, but accepts a real octave leap once it lasts long enough.
- **Tanpura.** Each string is built from up to 60 harmonics, and the "jawari" buzz is a resonance that sweeps downward as the note rings. This is computed in a Web Worker so the plucking never stalls.

## Not yet supported
- Raga mode, which would show only the swaras of a chosen raga, each with an allowed range. This is planned.
