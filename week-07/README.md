# Week 7: The Adaptation Decision and a Production Dataset

Question: can dynamic few-shot examples improve a model's labeling without any training or GPU?

## Task
Label short synthetic usability session notes for a smart insulin pen cap, CGM and app with one of five labels: `perception_error`, `cognition_error`, `physical_mismatch`, `close_call`, `correct_use`. The labels follow the IEC 62366-1 use-error categories, plus I added close call and correct use. All notes are invented. No real session data is used.

## Files
- `week7_adaptation.ipynb`: the full notebook
- `train.csv`: 200 training notes (40 per label)
- `eval.csv`: 50 evaluation notes (10 per label)

## Results (3 runs)
| | Zero-shot | Dynamic few-shot |
|---|---|---|
| Range | 40% to 52% | 98% to 100% |
| Average | 46% | about 99% |

Zero-shot was held down partly by Gemini adding extra words around correct labels. I found no group of notes where few-shot did worse than zero-shot.

## Decision
Use a clearer prompt (reply with only the label) together with dynamic few-shot. Fine-tuning is not needed on this evidence. Details are in the memo at the end of the notebook.

## Limits
Synthetic, template-built notes are easier than real ones, and some evaluation notes have near-copies in training. Scores are probably higher than real notes would give.

## To run
1. Install: `tiktoken`, `sentence-transformers`, `openai`, `python-dotenv`, `pandas`
2. Create a `.env` file next to the notebook containing `GEMINI_API_KEY=your_key`. The file is git-ignored and is not in this repo.
3. Run the notebook top to bottom.