# Hum-to-Harmony

An AI co-composer: hum the start of a melody and a sequence model suggests how it could continue.
Project for FGCT6020 AI for Creativity (UCA).

## What it does
1. **Hum → notes:** pitch tracking with pYIN (librosa) turns a phone recording of humming into MIDI notes. A 25 dB loudness gate removes background noise.
2. **Notes → continuation:** a model trained on 1,034 folk melodies predicts what comes next.
   - **Markov chain** (order 2, on intervals): the baseline
   - **LSTM** (2 layers, 256 units): predicts both the next pitch and the note length
3. **Playback:** the continuation is moved back into the hummer's key and voice range and played as audio.

## How to run
Open the notebooks in Google Colab, in this order:

| Notebook | What it does |
|---|---|
| `notebook/01_hum_to_notes.ipynb` | Pitch tracking of the hums, loudness gate and smoothing experiments |
| `notebook/02_dataset_and_markov.ipynb` | Dataset analysis and Markov baseline |
| `notebook/03_lstm.ipynb` | LSTM training, Markov vs LSTM comparison, listening-test clips |

The dataset downloads automatically. Upload the hum recordings from `data/` when a notebook asks for them.
A GPU is optional; training takes a few minutes on CPU.

## Repository structure
- `data/`: my hum recordings (my own voice)
- `notebook/`: Colab notebooks
- `outputs/`: figures and results
- `src/`: reusable code

## Data
[Nottingham folk tune dataset](https://github.com/jukedeck/nottingham-dataset) (cleaned MIDI version by Jukedeck, GPL-3 licence): 1,034 British and American folk melodies. Every tune is transposed to C for training.

## Key results
- Markov next-step accuracy on unseen tunes: 33.2% (naive baseline 18.9%)
- LSTM pitch accuracy: 41.4% (best epoch 4; overfitting after that)
- Notes in the hum's key: LSTM 90–100% vs Markov 54–60%

## Limitations
- Trained only on Western folk music, so it pulls other styles towards folk
- Key detection assumes major keys
- Tested on a small number of hums from one singer

## Use of AI tools
Claude (Anthropic) was used for drafting. This is declared in my AI declaration form.

## Author
Bibatshu
