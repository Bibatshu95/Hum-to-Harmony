# Model Card: Hum-to-Harmony melody LSTM

*A short, honest record of what this model is, what it does, and where its limits are. Structure adapted from Mitchell et al. (2019), "Model Cards for Model Reporting".*

## Model details

- **Type:** LSTM sequence model that generates melodies: given the notes so far, it predicts the next note's pitch and length. A pYIN pitch tracker turns a hum into notes before the model sees them.
- **Based on:** trained from scratch. Baseline for comparison: an order-2 Markov chain on intervals, also trained from scratch.
- **Architecture:** pitch embedding (64) + duration embedding (16) → 2-layer LSTM (256 hidden units, dropout 0.3) → two output heads (next pitch, next duration class).
- **Framework:** PyTorch [add version: run `torch.__version__` in Colab], Python 3, Google Colab. Pitch tracking: librosa (pYIN). MIDI handling: pretty_midi.
- **Training settings:** see `config.yaml` (final settings) and `outputs/experiment_log.csv` (all runs).
- **Author and date:** Bibatshu, November–December 2026 (FGCT6020 AI for Creativity, UCA).

## Intended use

- **Made for:** people who hum melodic ideas but don't read or write music notation, to get suggestions for how a short hummed melody could continue. It is a creative sketching aid: the user listens to suggestions and decides what to keep.
- **Not for:**
  - Recognising or finding existing songs (Query by Humming). It generates new notes; it does not search a song database.
  - Producing finished, commercial music: the output is a short monophonic sketch.
  - Music outside Western major-key styles, where its suggestions will be pulled towards British and American folk (see Limitations).
  - Judging anyone's singing ability.

## Training data

- **What:** the Nottingham folk tune dataset, cleaned MIDI version by Jukedeck ([github.com/jukedeck/nottingham-dataset](https://github.com/jukedeck/nottingham-dataset)), licence GPL-3.0. The melody tracks of 1,034 British and American folk tunes, about 197,000 notes.
- **Preprocessing:** tunes under 16 notes removed; every tune transposed to C using its key signature; note lengths grouped into 8 duration classes (0.25 to 4 beats); cut into 32-note windows overlapping by half; split 80/20 into train and test by tune (seed 42).
- **Under-represented:** everything that isn't Western folk. There is no pop, jazz or classical music, and no non-Western traditions (for example Indian, Arabic, East Asian or African music). Most tunes are in major keys (G and D are the most common key signatures), and the dataset contains only melodies, without lyrics or voices.
- **Hum recordings:** 5 phone recordings of my own voice (1 known tune, "Twinkle Twinkle", and 4 of my own melodies), used only for testing, never for training.

## Evaluation

| Evidence | What you measured | Result |
|---|---|---|
| Objective | Next-note pitch accuracy on unseen tunes (20% test split) | LSTM 41.4% at the best epoch (4). Markov baseline: 33.2% next-interval accuracy vs 18.9% for always guessing the most common step |
| Objective | Training vs test loss over 10 epochs | Test loss lowest at epoch 4, then rises while training loss keeps falling: overfitting. Best epoch kept |
| Objective | % of generated notes in the hum's key (5 hums × 10 samples × 3 temperatures) | LSTM 100% / 98% / 90% vs Markov 55% / 60% / 54% at temperature 0.5 / 1.0 / 1.5 |
| Objective | Pitch tracking errors on my hums | Loudness gate removed a false low note from all 5 hums; median smoothing rejected (it added or merged notes) |
| Subjective | Listening / think-aloud test with 5 people |User testing: "5 listeners rated 6 blind clips (3 Markov, 3 LSTM continuations of my hums) for musicality, fit and surprise (1–5). LSTM fitted the start better (3.93 vs 3.60) but was not rated more musical (3.67 vs 3.80) or surprising (3.60 vs 3.67). 3 of 5 said a melody the AI finishes would be the AI's."|

## Limitations and bias

- **Style bias:** trained only on Western folk, so any hum is continued "in folk style". A pop or non-Western melody gets folk-like suggestions. [to be added: results of humming 1–2 non-folk tunes]
- **Major-key assumption:** the key finder (Krumhansl–Schmuckler) only considers major keys, so minor or modal hums may be transposed and judged wrongly.
- **Pitch tracking errors:** pYIN can make held notes flicker between neighbouring notes (e.g. D♯3/E3 in hum_1) and can merge repeated notes when there is no clear gap. Errors in the transcription carry into the continuation.
- **The metric isn't musical quality:** "in key" counts correct notes, not whether a continuation is interesting or good. The LSTM's in-key advantage is partly a result of my design choice to transpose all tunes to C.
- **Rhythm of the input is ignored:** hummed notes are fed to the model as equal-length beats, so the user's rhythm doesn't shape the continuation.
- **Small test set:** tested on 5 hums from one singer (me).
- **Evaluation rigour:** the best epoch was selected using the test set; a separate validation set would give a fairer final score.

## Ethical considerations

- **Consent and copyright:** the training data is a public dataset of traditional folk tunes, released under GPL-3.0; its source notes that rights to part of the original collection sit with a named individual. The only voice recordings are my own. No personal data is collected.
- **Possible misuse:** the model is small, trained on traditional tunes and outputs short note sequences, so the risk of misuse is low. It could still present folk-style output as the "right" way to continue a melody, which narrows creative choices; the README and this card state that bias openly.
- **Authorship:** the user creates the opening melody and chooses which suggestion to keep; the model generates the continuation notes from patterns in folk tunes it learned. Under UK law (CDPA 1988 s9(3)), computer-generated works are attributed to the person who made the arrangements for their creation. Who "owns" a co-written melody is a question this project explores rather than settles.

## Recommendations

- Treat outputs as suggestions, not answers: listen, edit and choose.
- Hum clearly, with small gaps between notes, in a quiet room.
- Retrain on a broader dataset (e.g. a pop melody dataset) before using it for other styles, and test with singers other than me.
- Use a separate validation set for choosing the epoch and tuning settings.
- A newer pitch tracker such as Spotify's Basic Pitch may transcribe humming more accurately than pYIN and is worth comparing.
