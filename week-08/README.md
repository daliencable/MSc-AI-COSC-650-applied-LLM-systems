# Diabetes Assistant

A small assistant that answers diabetes questions in two ways:
- Guideline questions are answered from 8 public PDFs.
- Questions about three made-up patients are answered by calling glucose tools.
- I tested it on 14 questions and then had a second model grade the answers.

## Architecture Overview

When a question comes in, a router reads it and decides where it goes.

1. If the question mentions a patient, a patient ID e.g. P002 or the word "calculate", it's routed to the glucose tools.
2. Anything else is routed to the guidelines in the corpus PDFs.

**Guidelines** 
The PDFs are cleaned and split into 1,201 sentence chunks & the question is matched against them, and the 3 closest chunks go to Gemini with an instruction to answer from those chunks only.

**Glucose tools** 
Gemini can look up a patient's daily glucose averages, check whether a reading is in range, or run a calculation. It keeps calling tools until it has what it needs before answering. The calculator only accepts numbers and basic operators, and a tool call is checked before it is run.

## Where the pieces came from

This pulls together my earlier work in the course project, plus a starter template.

- **Loading, cleaning and retrieval** (Weeks 5 and 6): reading the PDFs, removing repeated headers and footers, sentence chunks, search.
- **Glucose tools** (Week 4): the patient data, range check, guarded calculator, argument checks, and the tool-calling loop.
- **Starter template:** the router, the grounded prompt, and the shape of the assistant and evaluation.
- **New here:** connecting the two paths, the test set, the judge, and the failure trace and fix.

## Why certain choice were made

- **Sentence chunks and cleaning:** splitting by paragraph gave only 22 chunks from the PDFs, and repeated page headers were showing up inside chunks.
- **Local embeddings and FAISS:** fast, free, and no extra API calls for search.
- **Answer from the context only:** to ensure the model doesn't fill gaps from memory, which is critical for a medical topic.
- **Tools for patient questions:** the numbers come from the data and a calculator vs from the model's guess.
- **A simple router:** cheap and easy to test. It also turned out to be the weak link in the chain (see below).

## Results

14 test questions: split between 10 about the guidelines and 4 about patients.

| Check | Result |
|---|---|
| Routing accuracy | 100% (86% before the fix) |
| Fact-found score | 43% |
| Judge correctness (1 to 5) | 2.93 |
| Judge grounding (1 to 5) | 4.86 |

The judge is a different model (`gemini-4-hydrogen`) from the one that answers (`gemini-3.5-flash`). By path, guideline questions scored 2.2 on correctness and 5.0 on grounding. Patient questions scored 4.75 and 4.5.

To summarize: when the passages didn't contain the answer, it stated that vs instead of guessing. The low correctness comes from search missing the right passage.

## The failure I traced

Two guideline questions went to the tool path because the router matched "how many" and "per". No tool ran, causing Gemini to answer from its own knowledge, but the answer still said it came from a "tool result". I changed the router to key on patient-specific words only, and routing increased from 86% to 100%. The full trace is provided in the notebook.

## Limitations

- Search returned the right passage for only 3 of the 10 guideline questions.
- The router only matches keywords. A patient question without the provided trigger words goes to the PDFs, and a guideline question that says "patient" goes to the tools.
- 14 questions is a small test set, and judge scores are estimates.
- The patient data is synthetic and the project is not meant for medical advice.
- To avoid copyright & use infringement, the corpus itself is not stored in the repository, to ensure it was used for educational purpose only.

**Next steps:**
Allow the model to choose between the two paths, and try rewriting the question before searching.

## How to run it

1. Install: `pip install numpy pypdf sentence-transformers faiss-cpu python-dotenv openai`
2. Put the PDFs in a `corpus/` folder. They are not included here. Sources:
   - CDC: `cdc_174262_DS1` (CDC Stacks 174262), `dprp-standards` (Diabetes Prevention Recognition Program), `On-your-way-to-preventing-type-2-diabetes` (CDC Stacks 148154)
   - WHO: `guidance-on-global-monitoring-for-diabetes`, `WHO-UCN-NCD-20.1-eng`
   - Minnesota Department of Health: `Optimal_Diabetes_Care`
   - `dsa509`: [check publisher]
   - `HPDP_Diabetes_guide_for_diabetes_care`: [check publisher]
3. Create a `.env` file with `GEMINI_API_KEY=your_key`.
4. Open `week8_capstone_Dalien_Cable.ipynb` and run all cells.

## AI use

Claude helped me scaffold this notebook and connect my earlier assignments together. I chose the topic, diabetes, because of my background in healthcare technology as 2 separate Diabetes tech companies as a Product Manager