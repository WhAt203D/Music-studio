# Add-ons for Music Studio (for people and AI)

## How to add
"📁 Project" tab → "➕ Open file" → choose the file. An add-on can be switched off or deleted there.
To change an add-on, edit the file and open it again under the same name.

## What "Open file" reads
| File | Result |
|---|---|
| mp3, wav, ogg, m4a, aac, flac and anything else your device can read | asks: "song onto a track" or "instrument" |
| mid, midi | notes; if a sound from the MIDI converter is hidden inside, that opens |
| project json | opens the project with its sounds |
| style json | adds a style to the randomizer |
| json with "type": "studio-addon" | add-on |
| js | program add-on |

## .json add-on (no programming)
Every section except "type" is optional. No comments in JSON.

    {
      "type": "studio-addon",
      "name": "Name",
      "instruments": [ ... ],
      "sounds":      [ ... ],
      "buttons":     [ ... ],
      "styles":      [ ... ],
      "theme":       { "variable": "color" },
      "css":         "button{border-radius:20px}"
    }

- instruments, option 1: {"name":"Name","base":"synth","params":{"cut":2500}}
  base: synth, piano, epiano, organ, bass, sub808, pluck, strings, pad, flute, brass, choir, bell, marimba, chip.
  For synth: wave, wave2 (sine, triangle, sawtooth, square; wave2 also off), det, sub, cut, res, fenv, a, d, s, r, vibR, vibD.
- instruments, option 2: {"name":"Name","harmonics":[1,0.5,0.3],"attack":0.01,"decay":0.3,"sustain":0.6,"release":0.3}
  harmonics: 1 to 64 numbers, the loudness of each harmonic.
- sounds: {"name":"Meow","data":"data:audio/mpeg;base64,...","root":60,"loop":false}
  "url" may replace "data" (needs internet the first time). root: MIDI note at which the sound is unchanged (60 = C4).
- buttons: {"label":"Text","addTrack":"Instrument or sound"} or {"label":"Text","bpm":140} or {"label":"Text","message":"Hi"}
- styles: same objects as in the "My styles" card (instructions and example are there).
- theme: values of the CSS variables at the top of index.html.

## .js add-on (any features)
Plain JavaScript with a Studio object. Only add files you trust: they can do everything the app can.

| Call | What it does |
|---|---|
| Studio.addInstrument({name, params, play}) | new instrument |
| await Studio.addSound({name, data or url, root, loop}) | new sound, returns it |
| Studio.addSoundTrack(sound, true/false) | track with a sound (true = whole song) |
| Studio.addStyle(style) | randomizer style |
| Studio.addButton(text, fn) | button in the Project tab |
| Studio.addPanel(title, (box, h) => {}) | your own panel in the Project tab |
| Studio.addCSS(string) | styling |
| Studio.getProject() | current project (read only) |
| Studio.change(project => {}) | change the project (undo works) |
| Studio.newTrack(instrument id) | a blank track for change |
| Studio.play(), Studio.stop(), Studio.toast(text), Studio.PPQ | control, message, ticks per quarter (96) |

params: [{id, label, min, max, default, step}] or [{id, label, options:[["value","Label"]], default}].

play(ctx, out, time, dur, freq, vel, params): ctx is an AudioContext or OfflineAudioContext, connect to out,
start at time, dur in seconds, freq in Hz, vel 0..1. Web Audio only, no setTimeout and no ctx.destination,
otherwise MP3/WAV export will not work.

Project: {name,bpm,bars,beats,tracks:[{name,inst,vol,pan,rev,dly,mute,params,notes:[{s,l,p,v}]}]}
s = start in ticks, l = length in ticks, p = note 0..127, v = velocity 0..1.

Examples are moy-instrument.json and moy-plagin.js.

## Ready prompt for an AI
> Make an add-on for my Music Studio strictly by the attached instructions. I want: ...
> Use .json if it is enough, otherwise .js. Use only the described functions. Give the whole file.
