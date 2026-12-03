# FinMind AI — Rule-Based Edition

A domain-specific finance chatbot built with Python and Gradio. It uses deterministic rules rather than a trained language model. No Ollama, LLM, RAG, embeddings, or external AI API is required.

## Features

Seven financial modes, three knowledge levels, eight deterministic financial tools (simple interest, compound interest, loan payments, price change, purchasing power, budget, expense summary, and savings planning). Includes budget and savings dashboards, rule-based budget insights, expense tables, and three Matplotlib charts.

## Architecture

```mermaid
flowchart TD
    A[User input] --> B[Text normalization]
    B --> C[Keyword and regex matching]
    C --> D[Rule engine]
    D --> E[Fixed response or Python function]
    E --> F[Gradio response]
```

## Installation and usage

Python 3.11 is recommended.

```bash
conda create -n chatbot python=3.11 -y
conda activate chatbot
pip install -r requirements.txt
python -m ipykernel install --user --name chatbot --display-name "Python (Chatbot)"
jupyter notebook
```

Open `Finance_Chatbot_RuleBased.ipynb`, select the Python (Chatbot) kernel, then choose Run All Cells. The notebook includes self-tests before the interface launch.

Open http://127.0.0.1:7864/?__theme=dark on the same computer. Public sharing is disabled by default. If the port is occupied, close the previous server or change the port in the launch cell.

## Example inputs

- Explain inflation.
- Calculate compound interest for 1000 JOD at 5% for 5 years.
- Calculate monthly loan payments for 10000 JOD at 5% for 5 years.

## Limitations

The chatbot supports predefined intents and input patterns, not arbitrary questions. Unsupported inputs may receive a fallback response. Language support is limited to implemented rules. No live external data is retrieved. Financial results depend on supplied inputs and simplified assumptions; budget classifications are heuristics. For educational use, not professional financial advice.

## Project files

- `Finance_Chatbot_RuleBased.ipynb` — application and self-tests
- `README.md` — documentation
- `requirements.txt` — dependencies
