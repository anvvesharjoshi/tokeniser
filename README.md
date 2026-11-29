# TokenVerse — Language Lab

TokenVerse is a browser-based educational explorer inspired by [the reference TokenVerse website](https://tokenverse-xi.vercel.app/). It shows how text becomes tokens, vocabulary IDs, and numerical vectors. Its dark interface uses blue, cyan, and violet accents.

## Features

- Home view with an interactive NLP pipeline and section navigation.
- Text playground with the three reference samples, character and word counters, generated token counter, clear control, and clickable token chips.
- Dynamic vocabulary with one row per unique lowercase token, IDs, types, and occurrence counts.
- Four-dimensional educational vectors with X, Y, Z, and W explanations.
- Three.js workspace with glowing token nodes, labels, axes, a grid, point inspection, rotation, zoom, pan, automatic rotation, pause, camera reset, and clear space.
- Chart.js scatter plot with labels, token IDs, exact coordinates, hover tooltips, and click selection.
- Shared token selection across the playground, dictionary, embedding cards, inspector, and plots.
- Concepts and examples for tokenization, token IDs, embeddings, and the complete NLP workflow.
- Responsive layouts, keyboard buttons, visible focus indicators, and reduced-motion support.

## Technologies

HTML5, inline CSS3, and vanilla JavaScript. Three.js r128 with its matching OrbitControls and Chart.js 4.4.2 load from CDNs. Fonts load from Google Fonts. There is no build step, framework, backend, or API key.

## NLP pipeline

1. The user enters text.
2. A Unicode-aware rule splits words, contractions, numbers, punctuation, and symbols. Whitespace separates tokens.
3. Lowercase token keys enter a shared dictionary. A stable string hash assigns an ID. A probe selects an unused ID if a hash bucket is occupied.
4. Four deterministic rules create a vector for each unique key. X uses word length. Y uses vowel count. Z uses an ID phase. W uses a hash signature. Each rule also uses stable hash values where applicable.
5. The 2D plot shows X and Y. The 3D plot shows X, Y, and Z. The inspector and cards show all four values. Coordinates are not scaled between views.
6. A real model would then process embeddings and positions through its layers, produce output probabilities, and decode selected token IDs. This application explains those stages; it does not run them.

## How it works

One `state` object contains the text, token sequence, unique vocabulary, selected token, rotation state, and 3D clear state. Tokenize Text rebuilds the generated views. The character and word counters update while the user types. The token counter reports the last generated sequence. Each sample fills the text box and runs tokenization.

Repeated lowercase keys share an ID and vector. All occurrences of a selected key highlight together. The dictionary shows the first spelling seen in the current text. Capitalized is a spelling category, not named-entity recognition. IDs remain stable during the session. Hash collisions use probing, so a collision's assignment can depend on the order in which colliding keys first entered that session.

Clear empties all generated views. Clear Space clears only the 3D points and current selection. Use Tokenize Text or a sample to repopulate that space. Reset Camera restores the initial position and pan target. Drag rotates, the wheel zooms, and right-drag pans. On touch screens, one finger rotates and two fingers zoom or pan. Every token also has a keyboard-accessible selection button outside the canvas.

## Setup

The project has exactly two source files: `index.html` and `README.md`. The `.git` directory contains repository metadata and is not an application file.

From this directory, run:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` in a current browser. You can also open `index.html` directly. Internet access is required to load the CDN libraries and fonts. No dependencies need to be installed in the project.

## Limitations

- This is an educational simulation. It does not use a pretrained tokenizer, embedding table, language model, or external inference API.
- Its rule-based tokenizer does not reproduce BPE, WordPiece, or any specific LLM vocabulary.
- Vectors use spelling and hash rules. They do not encode learned semantics, context, or reliable similarity. W is numeric only.
- Letter-count heuristics are designed around Latin vowels. Other scripts still tokenize, but the vowel rule is not linguistically meaningful for them.
- Repeated tokens occupy one point. Distinct points can overlap when their projected coordinates are close. The dictionary and cards can still select every token.
- Dense labels can overlap. The table and embedding grid scroll for long inputs. Large inputs can slow browser rendering.
- The 3D workspace requires WebGL. Network or graphics failures show a clear message. A browser without WebGL can still use the other views.
- Dependencies require network access on first load. There is no offline bundle or persistence of user text.

## License

The original repository license is preserved here to keep the required two-file structure.

MIT License

Copyright (c) 2026 anvvesharjoshi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
