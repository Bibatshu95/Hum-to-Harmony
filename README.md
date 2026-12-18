# Hum-to-Harmony

*An AI co-composer for people who hum musical ideas but can't write music: hum the start of a tune and the system suggests how the melody could continue.*

![Notes in the hum's key: Markov vs LSTM](outputs/markov_vs_lstm_inkey.png)

 

## About

- **Creative inspiration:** many people have tunes in their heads but no way to develop them without music notation. Query by Humming, a classic Music Information Retrieval task, uses humming to *find* existing songs. This project uses the same humming-to-notes front end to *create* music instead: can an AI help a singer finish their own melody without taking it over?
- **What it does:** the user hums a short melody into a phone. The system turns the recording into notes, and a model trained on folk tunes continues the melody, which is played back in the user's own key and voice range. The user controls what they hum and the sampling temperature (low = safe and predictable, high = surprising), and chooses which continuation to keep.

## How it works

| Part | What it is |
|---|---|
| Input | A phone recording of the user humming (3–10 seconds) |
| Pitch tracking | pYIN (librosa) with a 25 dB loudness gate, rounded to the nearest semitone |
| Model | Baseline: order-2 Markov chain on intervals. Main model: 2-layer LSTM (256 units) trained on 1,034 Nottingham folk melodies, predicting the next pitch and note length |
| Output | A 12-note continuation, transposed back to the user's key and range, played as audio |
| Interaction | The user picks the temperature (0.5, 1.0 or 1.5) and compares Markov and LSTM continuations |

## Getting started

**Run it in Colab:** open [`notebook/03_lstm.ipynb`](notebook/03_lstm.ipynb) → Runtime → Change runtime type → T4 GPU (optional; CPU also works) → upload the hum recordings from `data/` → Runtime → Run all.

The notebooks run in order:

| Notebook | What it does |
|---|---|
| [`01_hum_to_notes`](notebook/01_hum_to_notes.ipynb) | Pitch tracking of the hums; loudness gate and smoothing experiments |
| [`02_dataset_and_markov`](notebook/02_dataset_and_markov.ipynb) | Dataset analysis and the Markov baseline |
| [`03_lstm`](notebook/03_lstm.ipynb) | LSTM training, Markov vs LSTM comparison, continuations of the hums |

**Or locally:**
```bash
git clone https://github.com/Bibatshu95/Hum-to-Harmony.git
cd Hum-to-Harmony
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyter
jupyter notebook                 # then open the notebooks in order
```

Training settings are in [`config.yaml`](config.yaml); experiments are logged in [`experiment_log.csv`](outputs/experiment_log.csv).

## Usage

1. Record yourself humming a short tune on your phone ("da da da", with small gaps between notes).
2. Upload it to the notebook and run the transcription cell. Example, `hum_2`:
   `D♯3 D♯3 D♯3 D♯3 D♯3 D♯3 F♯3 F♯3 B2 D♯3`
3. Run the continuation cell to hear the hum followed by each model's continuation (temperature 1.0):
   - Markov: `F♯3 F♯3 D♯3 C♯3 B2 C♯3 D3 C♯3 B2 G2 B2 C3`
   - LSTM: `G♯3 G♯3 D♯3 G♯3 B3 A♯3 G♯3 G3 F3 D♯3 D3 C3`
4. Listen, compare, and change the temperature to make the continuation safer or more surprising.

## Data

| Dataset | Source | Licence | Notes |
|---|---|---|---|
| Nottingham folk tunes (MIDI melodies) | [jukedeck/nottingham-dataset](https://github.com/jukedeck/nottingham-dataset) | GPL-3.0 | 1,034 British and American folk melodies, about 197,000 notes. Tunes under 16 notes removed; every tune transposed to C using its key signature; note lengths grouped into 8 classes; 80/20 train/test split (seed 42) |
| My hum recordings | Recorded by me on my phone | My own voice | 5 hums (1 known tune, "Twinkle Twinkle", and 4 of my own melodies), in `data/` |

## Results

- **Model performance:**
  - Markov next-step accuracy on unseen tunes: **33.2%**, against a naive baseline of 18.9%.
  - LSTM pitch accuracy on unseen tunes: **41.4%** at its best epoch (4); test loss rises after that (overfitting, see `outputs/lstm_loss_curve.png`).
  - Notes generated in the hum's key (5 hums × 10 samples): **LSTM 90–100% vs Markov 54–60%** across temperatures 0.5–1.5.
- **User testing:** "5 listeners rated 6 blind clips (3 Markov, 3 LSTM continuations of my hums) for musicality, fit and surprise (1–5). LSTM fitted the start better (3.93 vs 3.60) but was not rated more musical (3.67 vs 3.80) or surprising (3.60 vs 3.67). 3 of 5 said a melody the AI finishes would be the AI's."

## Limitations

- Trained only on Western folk music, so it pulls other styles towards folk.
- Key detection assumes major keys; minor and modal hums may be judged unfairly.
- "In key" is not the same as "good": the metric doesn't measure musical quality.
- pYIN struggles with wobbly pitch (notes flicker between neighbours) and can merge repeated notes.
- Tested on a small number of hums from one singer.
- The best epoch was chosen on the test set; a separate validation set would be more rigorous.

## Repository structure

```
README.md          this file
requirements.txt   Python packages needed
config.yaml        LSTM training settings
data/              my hum recordings (.mp4)
notebook/          Colab notebooks, run in order 01 → 02 → 03
outputs/           figures (pitch tracks, loss curve, model comparison) and experiment_log.csv
src/               reusable code
```

## Credits

- [librosa](https://librosa.org/) (pYIN pitch tracking: Mauch & Dixon, 2014), [pretty_midi](https://github.com/craffel/pretty-midi), [PyTorch](https://pytorch.org/)
- [Nottingham folk tune dataset](https://github.com/jukedeck/nottingham-dataset), cleaned by Jukedeck
- Key finding based on the Krumhansl–Schmuckler key profiles
- Claude (Anthropic) was used for drafting documentation and for assist with code failures, to generate a pipeline diagram and google form for listening test ; details are in the AI declaration form of my report.
