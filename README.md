# 🥗 MacroChef Ops

**An agentic meal planner that treats the LLM as untrusted.** The model composes one day meal plans for a meal delivery company. Python code recomputes every macro and screens every ingredient for allergens before a plan is accepted.

It reads client profiles, dietary restrictions and macro targets from a synthetic operations database, and grounds nutrition claims with RAG over the official *Dietary Guidelines for Americans*, cited by page. The project shows tool calling written from scratch, RAG, deterministic validators and evals.

[![CI](https://github.com/Ayush78697869/macrochef-ops/actions/workflows/ci.yml/badge.svg)](https://github.com/Ayush78697869/macrochef-ops/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![License MIT](https://img.shields.io/badge/license-MIT-green)

<p align="center">
  <img alt="The Streamlit app with client CL-1002 selected: vegetarian, wheat allergy, targets of 1500 kcal and 83 g protein, and a button to build tomorrow's plan." src="docs/ui.png" width="830">
</p>

## How it works

1. **Profile.** `get_client_profile` fetches diet, allergies and targets from SQLite.
2. **Search.** `search_meals` queries the catalog and excludes allergens through keyword expansion, so "dairy" also catches paneer, cheddar and yogurt.
3. **Compute.** `compute_plan_macros` adds calories and protein in code, not in the LLM.
4. **Validate.** `check_plan_against_targets` checks a 10% macro tolerance and zero allergen violations.
5. **Ground.** `lookup_nutrition_guidance` retrieves cited excerpts from the guidelines PDF.

## Architecture

| Component | Tech | Purpose |
|---|---|---|
| LLM client | OpenAI compatible (Ollama locally, Groq when deployed) | One interface, provider swapped by an environment variable |
| Ops database | SQLite snapshot of synthetic Faker data | Reproducible, no live Airtable needed for demos |
| RAG pipeline | ChromaDB with all-MiniLM-L6-v2 | PDF chunking, embedding and cited retrieval |
| Agent loop | Tool calling written from scratch, no framework | 5 tools, error feedback and a step cap |
| Validators | Deterministic Python functions | Macro math and allergen screening, never the LLM |
| UI | Streamlit | Client picker, chat and visible tool calls |

## Outputs

Everything in the first three parts runs without an LLM, a network or an Airtable account.

### Snapshot and tests

```text
$ python -m src.snapshot_airtable --offline
snapshot: data/airtable_snapshot.json (925 records)
ops.sqlite: {'clients': 25, 'meals': 600, 'orders': 300}

$ python -m pytest tests -q
........                                                                 [100%]
8 passed in 0.98s
```

### The validators on one client

Client CL-1002 is vegetarian, allergic to wheat, and targets 1500 kcal and 83 g of protein. A first attempt with the top rated meal in each slot, after the wheat and vegetarian filters, is rejected. The report says by how much.

```python
>>> from pprint import pprint
>>> from src import tools
>>> pprint(tools.check_plan_against_targets(
...     ["recMEA00114", "recMEA00203", "recMEA00391", "recMEA00474"],
...     {"calories": 1500, "protein_g": 83}, allergies=["wheat"]), sort_dicts=False, width=100)
{'pass': False,
 'detail': {'calories': {'target': 1500, 'actual': 2099.0, 'deviation_pct': 39.9, 'pass': False},
            'protein_g': {'target': 83, 'actual': 112.0, 'deviation_pct': 34.9, 'pass': False}},
 'allergen_violations': [],
 'missing_ids': []}
```

Swapping two meals brings the plan inside the tolerance. This is the loop the agent runs: propose, check in code, swap, check again.

```python
>>> pprint(tools.check_plan_against_targets(
...     ["recMEA00077", "recMEA00203", "recMEA00432", "recMEA00474"],
...     {"calories": 1500, "protein_g": 83}, allergies=["wheat"]), sort_dicts=False, width=100)
{'pass': True,
 'detail': {'calories': {'target': 1500, 'actual': 1608.0, 'deviation_pct': 7.2, 'pass': True},
            'protein_g': {'target': 83, 'actual': 85.0, 'deviation_pct': 2.4, 'pass': True}},
 'allergen_violations': [],
 'missing_ids': []}
```

| Slot | Meal | Calories | Protein |
|---|---|---:|---:|
| Breakfast | Lentil curry with brown rice | 327 | 14 g |
| Lunch | Egg skillet with greek yogurt | 628 | 22 g |
| Dinner | Black Bean stir fry with spinach | 477 | 31 g |
| Snack | Black Bean salad with sesame dressing | 176 | 18 g |
| **Total** | | **1,608** | **85 g** |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/plan_check_dark.png">
    <img alt="Deviation from target for client CL-1002. First plan, rejected: 2,099 kcal is 39.9% over and 112 g of protein is 34.9% over. After two swaps, accepted: 1,608 kcal is 7.2% over and 85 g is 2.4% over, both within the 10% band." src="docs/plan_check_light.png" width="830">
  </picture>
</p>

### Allergen screening by keyword expansion

For four of the seven allergens in this catalog, a plain search for the allergy word finds nothing. The keyword map is what makes the screen work.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/allergen_screen_dark.png">
    <img alt="Meals flagged per allergy across the 600 meal catalog. Found only through the keyword map: dairy 191, shellfish 67, soy 63, wheat 58. Found by the allergy word itself: egg 64, sesame 58, peanut 56. The word alone finds 178 of the 557 matches." src="docs/allergen_screen_light.png" width="830">
  </picture>
</p>

| Allergy | Meals with the allergy word | Meals flagged by the keyword map | Matched through |
|---|---:|---:|---|
| Dairy | 0 | 191 | cheddar, yogurt, paneer |
| Shellfish | 0 | 67 | shrimp |
| Egg | 64 | 64 | egg |
| Soy | 0 | 63 | tofu |
| Sesame | 58 | 58 | sesame |
| Wheat | 0 | 58 | noodle |
| Peanut | 56 | 56 | peanut |

Tree nuts are in the keyword map as well, but no meal in this catalog contains one.

```python
>>> tools.find_allergen_violations(["recMEA00349"], ["wheat"])
[{'meal_id': 'recMEA00349', 'name': 'Paneer skillet with noodles', 'allergens_found': ['wheat']}]
```

### Evals

| Metric | Result |
|---|---|
| Retrieval hit@5 | 3/10 (0.30) |
| Retrieval MRR | 0.092 |
| Agent plan pass rate | 2/4 (50%) |
| Allergen violations | 0 (deterministic) |

These numbers come from a local run on qwen3:8b. The 8B model sometimes skips the `PLAN_JSON` line on flows that need several tools. A deployment would use a 70B model on Groq for more reliable tool use.

## Quick start

```bash
# 1. Clone and set up
git clone https://github.com/Ayush78697869/macrochef-ops.git
cd macrochef-ops
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 2. Build the offline snapshot and run the tests (no Airtable, no LLM)
python -m src.snapshot_airtable --offline
python -m pytest tests -q
```

The agent and the RAG pipeline need two more things.

1. **A model.** Copy `.env.example` to `.env`. For a local run, install Ollama and pull `qwen3:8b`. For Groq, set `LLM_PROVIDER=groq` and `GROQ_API_KEY`.
2. **The guidelines PDF.** Save the [Dietary Guidelines for Americans, 2020 to 2025](https://www.dietaryguidelines.gov/sites/default/files/2020-12/Dietary_Guidelines_for_Americans_2020-2025.pdf) as `data/raw/docs/dga_2020-2025.pdf`.

```bash
# 3. Index the PDF, then run the agent or the app
python -m src.ingest_docs
python -m src.agent --verbose
streamlit run src/app.py

# 4. Run the evals
python -m evals.retrieval_eval
python -m evals.agent_eval
```

## Design decisions

* **A tool calling loop written from scratch (about 40 lines) instead of LangChain.** Every failure mode is visible. Malformed tool calls are fed back as error results so the model retries, with a step cap so it cannot loop forever.
* **The LLM never does arithmetic.** Meal ids go to deterministic validators that recompute macros from SQLite and screen allergens in code.
* **Allergen screening uses keyword expansion.** Plain substring matching missed derived ingredients. That gap was found through testing and is locked in with a unit test.
* **Snapshot ETL instead of live Airtable queries.** Runs and evals are reproducible, there are no rate limits in the hot path, and the deployed demo ships data instead of credentials.

## Limits and next steps

* Plans cover a single day.
* Keyword allergen screening is not medical grade. It reads meal names and ingredient lists, so a sandwich or a wrap passes a wheat check unless its ingredients name bread or tortilla.
* Diet, such as vegetarian, is enforced by the prompt and not yet by a validator.
* Synthetic macros are plausible but not lab verified.
* The retrieval eval set is small, 10 questions, and is being expanded.

Next: planning several days as constrained optimization, hybrid retrieval with a reranker, personalization from order history, and response streaming.

## Data and licenses

All operational data is synthetic: clients and orders generated with Faker and a generated meal catalog. No production data of any company is used. Names and emails come from Faker and can change with its version, while ids, diets, targets and meals are seeded. The *Dietary Guidelines for Americans, 2020 to 2025* is a US government publication in the public domain. Code: MIT.
