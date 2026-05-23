# FluentVoice — Build Instructions

## What to Build
One single HTML file.
User records voice or uploads audio.
AI analyzes it.
Shows fluency report.
Nothing else.

## How to Use This File in Windsurf
```
1. Drop this file in your project folder
2. Open Cascade
3. Select Claude Opus or Sonnet
4. Type: "Read FLUENTVOICE.md and build it"
5. Done
```

## The API
Already built. Just call it.

```
URL:    PASTE_URL_HERE
Method: POST
Field:  "audio" (any audio file)
```

Response:
```json
{
  "transcript":    "I w-w-want to go...",
  "fluency_score": 67.2,
  "severity":      "moderate",
  "speech_rate":   112,
  "disfluencies": [
    {"type": "block",        "start": 3.2,  "end": 3.8},
    {"type": "word_rep",     "start": 11.1, "end": 11.9},
    {"type": "prolongation", "start": 18.4, "end": 18.9}
  ],
  "pauses": [
    {"start": 5.2, "end": 6.0, "duration": 0.8}
  ],
  "timeline": [
    {"time": "0:03", "event": "block"},
    {"time": "0:11", "event": "word_rep"}
  ]
}
```

## Design
```
Navy:   #1B2B5E
Gold:   #C9A84C
White:  #FFFFFF
Font:   Plus Jakarta Sans (Google Fonts)
Feel:   Clean. Medical. Minimal.
```

## Four Screens in One HTML File

```
Screen 1 — Home
  Logo + title
  Big record button
  Upload file button

Screen 2 — Recording
  Live waveform (wavesurfer.js)
  Timer 00:00
  Stop button

Screen 3 — Processing
  Loading spinner
  "Analyzing your speech..."

Screen 4 — Report
  Fluency score (big circular gauge)
  Severity badge
  Speech rate in wpm
  Timeline list with timestamps
  Disfluency list with types
  Pause count
  Transcript text
  Record Again button
```

## Severity Colors
```
mild:     #22C55E  score > 75
moderate: #F59E0B  score 50-75
severe:   #EF4444  score < 50
```

## Disfluency Icons
```
block        → 🔴
prolongation → 🟣
word_rep     → 🟡
sound_rep    → 🔵
interjection → ⚪
pause        → ⏸
```

## Deploy
```
Save as index.html
Push to GitHub
Enable GitHub Pages
Done
```
