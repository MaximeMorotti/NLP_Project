# One Piece — Next-Chapter Event Prediction (NLP POC)

A simplified proof of concept of GUESS.ARC: from chapters 1…t of One Piece, predict which event types will appear in chapter t+1.

## Language

### Corpus

**Chapter**:
One published instalment of the One Piece manga, identified by its number; it is the time step of the sequence.
_Avoid_: episode, page

**Chapter summary**:
The "Long Summary" text of the chapter's page on the English One Piece Fandom wiki; the only textual representation of a Chapter in this POC.
_Avoid_: chapter text, short summary, synopsis

**Corpus**:
Every published Chapter that has a Chapter summary.

### Events

**Event type**:
A category from a closed vocabulary (fight, defeat, death, revelation, recruitment, arrival, escape, capture, devil fruit); a Chapter either contains an Event type or it does not, with no participants and no phase.
_Avoid_: Event (reserved for GUESS.ARC's richer concept), tag

**True events**:
The set of Event types present in a Chapter, detected from its Chapter summary; flashback content counts like any other content. They are the ground truth.
_Avoid_: labels, ground truth

**Prediction**:
A ranking of Event types by their probability of appearing in Chapter t+1, produced from Chapters 1…t only.
_Avoid_: forecast

### Evaluation

**Temporal split**:
The partition of the Corpus into consecutive blocks of Chapters (train, then validation, then test); no Chapter ever sees later information.
_Avoid_: random split

**Frequency baseline**:
A Prediction that always ranks Event types by their frequency in the training Chapters.

**Persistence baseline**:
A Prediction that repeats the True events of Chapter t for Chapter t+1.

**Walk-forward evaluation**:
For each test Chapter t, update the model with the Chapters ≤ t, then produce the Prediction for t+1 and score it against the True events of t+1.
_Avoid_: online evaluation, rolling split

**Update strategy**:
How the model is updated between two Predictions: static (no update), periodic retraining (from scratch every K Chapters), or incremental fine-tuning (a few gradient steps on the newest windows plus a replay sample of older ones).

**Update step**:
One application of an Update strategy after Chapter t is published, before the Prediction for t+1.
