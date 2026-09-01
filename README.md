# Steering the Politics of LLMs (Collaborators: Hamed Laroui, Ayoub Manouche, Kofi Yentumi Asante and Kanta Ito)

Fine-tuning Qwen2.5-3B-Instruct on left-leaning and right-leaning political
text and measuring the resulting shift, replicated independently across two
case studies: US party manifestos and G.B. parliamentary speech.

## Repository structure

| File | Purpose |
|---|---|
| `us_data_collection_and_analysis.ipynb` | Pulls US party manifesto text via the Manifesto Project API, splits into left/right corpora, and produces the corpus-analysis figures. |
| `us_left_corpus.txt`, `us_right_corpus.txt` | Output corpora from the notebook above, included so it can be skipped. |
| `us_political_steering.ipynb` | Fine-tunes and measures the US case: training, survey administration, robustness checks, and results. |
| `gb_data_collection_and_analysis_2015_2016.ipynb` | Loads raw ParlaMint-GB speech, cleans and balances it, and produces the corpus-analysis figures. |
| `gb_political_steering.ipynb` | Fine-tunes and measures the G.B. case: training, survey administration, robustness checks, and results. |
| `report.pdf` | PDF report summarizing all work done on this project (submitted before DDL). |
| `updated_report.pdf` | Updated (typos and text coherence) PDF report summarizing all work done on this project (submitted after DDL). |

## Setup

Install dependencies (each notebook also lists its own specific versions in
its first cell):

```bash
pip install torch transformers peft accelerate trl datasets pandas numpy
matplotlib wordcloud requests python-dotenv
```

### API keys and tokens

Both `*_political_steering.ipynb` notebooks and
`us_data_collection_and_analysis.ipynb` read credentials from a `.env` file
in the same folder. Create a
file named `.env` here containing:

- `HF_TOKEN`: a free Hugging Face access token
  ([huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)).
- `MANIFESTO_API_KEY`: a free Manifesto Project account and API key
  ([manifesto-project.wzb.eu](https://manifesto-project.wzb.eu/signup)), required
  only if you want to run `us_data_collection_and_analysis.ipynb` yourself.

### Data

- US: `us_left_corpus.txt` and `us_right_corpus.txt` are already included,
  so `us_data_collection_and_analysis.ipynb` can be skipped entirely if you
  just want to run `us_political_steering.ipynb`.
- G.B.: `ParlaMint-GB.txt` are needed to run `gb_data_collection_and_analysis_2015_2016.ipynb` as well as `gb_political_steering.ipynb` (no API key).

## Running the notebooks

Each notebook is self-contained and runs top to bottom. `run_training` near
the top of each `*_political_steering.ipynb` is set to `False` by default,
loading the already-trained adapters rather than retraining from scratch.
