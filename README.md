# Assignment 1 — Detecting Scientific Conflicts with Prompting

Engineering with Generative AI · Winter Semester 2026/27

This notebook tests whether an LLM can identify a scientific disagreement from two paper abstracts or selected evidence sections. It runs four prompting strategies on each of three paper pairs with Groq's Qwen 3.8 27B model (`qwen/qwen3.8-27b`).

## Paper pairs

| Pair ID | Papers | Reference answer |
|---|---|---|
| `maan-pair1` | Brassard et al. (1993) and Mayers (1997) on quantum bit commitment | [Contradictory results](contradictory_result/gold_label.json) |
| `maan-pair2` | Lei et al. (2023) and Fletcher et al. (2024) on LICO | [Replication failure](replication_failure/gold_label.json) |
| `maan-pair3` | Sunshine et al. (2009) and Akhawe and Felt (2013) on Firefox SSL warnings | [Methodological disagreement](methodological_disagreement/gold_label.json) |

Each pair folder contains both PDFs. Its gold label records the full bibliographic details, the reference claim, and the evidence from each paper.

## Run the notebook

1. Upload [Assignment_1_Prompting.ipynb](Assignment_1_Prompting.ipynb) to Google Colab.
2. In the Colab sidebar, click the key icon to open **Secrets** and choose **Add new secret**. Name it `GROQ_API_KEY`, paste your Groq API key as the value, and turn on **Notebook access** for that secret.
3. Run the setup cells in order. The first installs the `groq` package, and the connection cell reads your key from Colab Secrets.
4. Run the paper input and prompt strategy cells. The four strategies are direct zero-shot, structured comparison, few-shot with an example, and checking the apparent conflict. Within each run, every strategy receives the same labeled Paper A and Paper B text for a given pair.
5. Run both comparison cells, then both save cells. This attempts 12 requests per input set and writes the following files in the notebook's working directory. Running the save cells again replaces the existing files.

   - [`prompting_results_abstract.json`](prompting_results_abstract.json)
   - [`prompting_results_evidence.json`](prompting_results_evidence.json)

For a local run, open the notebook in VS Code or Jupyter with a Python 3 kernel and set `GROQ_API_KEY` in your environment or enter it when the notebook prompts you. To launch Jupyter from the repository root, use these commands.

```bash
python -m pip install notebook
python -m notebook Assignment_1_Prompting.ipynb
```

The notebook sends a temperature of `0.3` and a completion limit of `5000` for both runs. The evidence export currently records `0.5` in its temperature field because that value is hard-coded in the results cell. Responses can vary across reruns. If a request returns `RateLimitError`, wait for the quota to reset before retrying.

## Review the results

Each successful row contains a `prediction` with `conflicting_claim`, `conflict_type`, and `explanation`. The export also records the pair ID, prompt strategy, raw response, and token usage where available. Rows with an API error have an empty prediction.

Match each prediction to the gold label by `pair_id`. Check the claim and conflict type, then score the explanation manually from 1 to 5. The assignment report compares these scores by prompt strategy, explains a model mistake, and discusses which evidence was missing from the abstracts.
