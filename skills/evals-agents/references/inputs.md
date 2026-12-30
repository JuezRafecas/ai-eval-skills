# Separate perception, extraction, and use

When an agent receives a file, retain a reference to the authorized original, the actual representation delivered, and the output. Link each important field to the corresponding page, region, row, or element. Avoid duplicating the original file.

## PDF extraction

Where available, sample native text, scans, multiple columns, and tables. Compare the rendered view with extracted text. For tables, check that amounts, units, and row labels stay associated. A complete set of words in scrambled columns is already an extraction failure.

Repeat with a manually corrected transcription and the same request. If performance improves only with corrected text, extraction contributed to the problem. If both inputs fail, inspect downstream processing too. Flag missing originals.

## Long documents

- **Fixed-size output.** For clause lookup, place evidence at the beginning, middle, and end of documents of different lengths alongside similar distractors. Score the answer and evidence location.
- **Output that grows with input.** For product extraction, measure coverage, duplicates, and field accuracy per row. Increase chunk size progressively. Check merging and split rows separately. Inspect output limits as well as input limits.

## Images

For image reading, distinguish object presence, counting, spatial relationships, and label reading. Compare against human annotations on the original and the crop or resolution the model actually received. A fluent description may still omit the requested detail.

```md
| Case | Page or region | Verified value | Extraction | Original result | Corrected input result | First defect | Missing evidence |
|---|---|---|---|---|---|---|---|
```
