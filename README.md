# Detecting Scientific Conflicts with Prompting and RAG

Engineering with Generative AI · Winter Semester 2026/27

Both assignments use the same three paper pairs, gold labels and Groq model (`qwen/qwen3.8-27b`). The main question is whether the model can identify what the papers disagree about and explain why.

| Assignment | What the model receives |
|---|---|
| [1. Prompting](Assignment_1_Prompting.ipynb) | Abstracts or selected sections from both papers, tested with four prompting strategies |
| [2. Retrieval-augmented generation (RAG)](Assignment_2_RAG.ipynb) | Passages retrieved from both full papers, with source labels for citations |

## Paper pairs

| Pair ID | Papers | Reference answer |
|---|---|---|
| `maan-pair1` | Brassard et al. (1993) and Mayers (1997) on quantum bit commitment | [Contradictory results](contradictory_result/gold_label.json) |
| `maan-pair2` | Lei et al. (2023) and Fletcher et al. (2024) on LICO | [Replication failure](replication_failure/gold_label.json) |
| `maan-pair3` | Sunshine et al. (2009) and Akhawe and Felt (2013) on Firefox SSL warnings | [Methodological disagreement](methodological_disagreement/gold_label.json) |

Each pair folder contains both PDFs. Its gold label records the full bibliographic details, the reference claim, and the evidence from each paper.

## Groq setup for both notebooks

Open the notebook you want to run in [Google Colab](https://colab.research.google.com/). In the sidebar, click the key icon to open **Secrets**. Choose **Add new secret**, name it `GROQ_API_KEY` and paste your Groq API key as the value. Turn on **Notebook access** for each notebook. If the secret already exists, you only need to grant access.

Keep the key in Colab Secrets. Never paste it into a notebook cell or commit it to GitHub.

## Assignment 1 — Detecting scientific conflicts with prompting

### Run the notebook

1. Open [Assignment_1_Prompting.ipynb](Assignment_1_Prompting.ipynb) and run the setup cells in order. They install `groq` and connect to the model.
2. Run the paper input and prompt strategy cells. The four strategies are direct zero-shot, structured comparison, few-shot with an example, and checking the apparent conflict. Within each run, every strategy receives the same labeled Paper A and Paper B text for a given pair.
3. Run both comparison cells, then both save cells. This attempts 12 requests per input set and writes the following files in the notebook's working directory. Running the save cells again replaces the existing files.

   - [`prompting_results_abstract.json`](prompting_results_abstract.json)
   - [`prompting_results_evidence.json`](prompting_results_evidence.json)

For a local run, open the notebook in VS Code or Jupyter with a Python 3 kernel and set `GROQ_API_KEY` in your environment or enter it when the notebook prompts you. To launch Jupyter from the repository root, use these commands.

```bash
python -m pip install notebook
python -m notebook Assignment_1_Prompting.ipynb
```

The notebook sends a temperature of `0.3` and a completion limit of `5000` for both runs. The evidence export currently records `0.5` in its temperature field because that value is hard-coded in the results cell. Responses can vary across reruns. If a request returns `RateLimitError`, wait for the quota to reset before retrying.

### Review the results

Each successful row contains a `prediction` with `conflicting_claim`, `conflict_type`, and `explanation`. The export also records the pair ID, prompt strategy, raw response, and token usage where available. Rows with an API error have an empty prediction.

Match each prediction to the gold label by `pair_id`. Check the claim and conflict type, then score the explanation manually from 1 to 5. The assignment report compares these scores by prompt strategy, explains a model mistake, and discusses which evidence was missing from the abstracts.

## Assignment 2 — Grounding conflict detection with RAG

This notebook searches the full text of all six papers. It reuses Prompt 2 from Assignment 1 and asks the model to cite the evidence for every statement in its explanation. You can run it without running Assignment 1 first.

### Run in Google Colab

1. Download the three paper folders from this repository. If you downloaded the repository as a ZIP, extract it on your computer first.
2. Open [Assignment_2_RAG.ipynb](Assignment_2_RAG.ipynb) in Colab, enable access to `GROQ_API_KEY` and run the installation and Groq setup cells in order.
3. Run the upload cell. At each prompt, select **both PDFs and the matching `gold_label.json` together**. Upload one pair at a time in the order below. Keep the original filenames.

   | Upload | Pair ID | Folder |
   |---|---|---|
   | 1 | `maan-pair1` | [contradictory_result](contradictory_result/) |
   | 2 | `maan-pair2` | [replication_failure](replication_failure/) |
   | 3 | `maan-pair3` | [methodological_disagreement](methodological_disagreement/) |

4. Confirm that the notebook loaded six PDFs and three gold labels. Run the cells that convert, split, embed and index the papers. The notebook reads paper titles from the gold labels. It keeps the reference claims, conflict types and evidence out of the model prompt.
5. Run the retrieval and generation cells, then the experiment cell. It sends six requests to Groq, one for each pair and setting, before any retries. Rerunning this cell sends the requests again.
6. Run the final save cell. Download `assignment_2_rag_results.json` from the Colab **Files** panel before ending the session. Rerunning just the save cell does not call Groq.

### How retrieval works

Docling converts each PDF to Markdown. The notebook splits each page by headings, then creates chunks of up to 1,500 characters with up to 500 characters of overlap. Each chunk keeps its paper, section, PDF page and chunk ID.

The notebook uses `BAAI/bge-base-en-v1.5` to embed the chunks and stores them in Chroma. It searches each paper separately using the same question for the pair and ranks passages by cosine similarity. Both runs use the same prompt and model with a temperature of `0.3` and a completion limit of `5000` tokens.

### Results and manual review

I tested whether retrieving fewer passages would reduce irrelevant text. The table compares conflict types against the three gold labels. Token counts include input and output across all three pairs.

| Run | Passages per paper | Correct conflict types | Total tokens |
|---|---:|---:|---:|
| `rag_baseline` | 5 | 3 of 3 | 10,312 |
| `rag_fewer_passages` | 3 | 2 of 3 | 6,787 |

Using three passages saved 34.2% of tokens. For the Firefox pair, the model compared two lab studies and missed the field study. It classified the disagreement as a replication failure.

The results file contains the question, retrieved passages, prediction and token usage for each run. To review each pair manually, compare the claim and conflict type with the gold label and the Assignment 1 Prompt 2 answers. Check whether the retrieved text contains the evidence listed in `evidence_a` and `evidence_b`.

For each statement in the explanation, match the citation to a `chunk_id` in the same result and read the passage. For example, `[A-p008-c03]` means Paper A, PDF page 8, chunk 3. Check that the passage supports the statement, and flag statements with missing citations.
