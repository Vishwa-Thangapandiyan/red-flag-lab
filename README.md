# Red Flag Lab

## What it is

Red Flag Lab scores companies for signs of earnings manipulation, meaning profits made to look better than they are. It uses the Beneish M-score, a published formula that combines 8 ratios from a company's financial statements into one number. A score above -1.78 gets flagged. An LLM agent then explains the score in plain language: what pushed it up, what innocent reasons there could be, and what the numbers can't tell you. I'm building it by hand, without an agent framework, to learn finance and how agents work inside.

## Backtest: FY2008

| Company | M-score | Flagged? | Verdict | Why |
|---|---|---|---|---|
| Satyam | -1.89 | No | **Missed** (this was a fraud) | The fraud turned fake bills into fake "paid" cash, so the ratios that watch unpaid bills, margins and cash stayed quiet. |
| Infosys | -2.09 | No | **Correct** | No ratio went past its cut-off. |
| Wipro | -1.70 | Yes | **False alarm** | Big acquisitions added a lot of goodwill, which pushed the asset quality ratio (AQI) to 1.93. |

Three companies is far too few to judge the formula. The point is to see *why* it gets each one right or wrong.

The numbers come from each company's FY2008 Form 20-F, as first published. [mapping_notes.md](mapping_notes.md) has the sources and every judgement call.

## How it works

```
SEC 20-F data (entered by hand)
        |
        v
pandas ratios (8 of them)
        |
        v
M-score (flag if above -1.78)
        |
        v
build_packet (scores + raw numbers + benchmarks)
        |
        v
LLM  <-----------------------------+
        |                          |
        v                          |
check_reply --- problems? ---> retry with feedback (2 attempts in total)
        |                          |
        | no problems              | still failing
        v                          v
log: "passed"                log: "gave_up"
```

Python does all the maths. The LLM only explains it.

## Agent anatomy

| Part | What it does | Gotcha |
|---|---|---|
| `build_packet` | Collects one company's scores, raw numbers and benchmarks into a dict. | Round only the copy the model sees, never the maths. It also needs the previous year's row, so it fails for a company's first year. |
| Messages and roles | A list of messages: `system` holds the rules, `user` holds the packet, `assistant` holds the model's earlier replies. | A stray comma after the closing `]` turns the list into a tuple, and `.append` stops working. |
| Model call | Sends the messages to the LLM and gets text back. | The code sets no timeout, so a slow reply looks like a frozen notebook. |
| `json.loads` | Turns the reply from JSON text into a Python dict. | It crashes if the reply isn't valid JSON, so catch `JSONDecodeError` inside the loop. |
| `check_reply` | Checks that every section is there, the numbers match the packet and the field names are real. | It can't tell whether the explanation is right. |
| Retry with feedback | Adds the bad reply and a list of its problems to the messages, then asks again. | The model only knows what you send it, so leave out the feedback and it gets the same question again. |
| `log_run` | Adds one JSON line per run to `logs/runs.jsonl`. | Call it on both exits, "passed" and "gave_up", or failed runs disappear. |

## In my own words

> build_packet builds the whole packet of numbers. Then the model is called, up to twice. The reply is turned from JSON text into a dict, checked for problems, and returned if there are none. If there are problems, the model's reply and a note listing the problems are added to the messages, and the model is called again to fix them.

## Lessons learned

- **One comma can break everything.** `message = [...],` is a tuple, not a list.
- **Set a timeout.** Without one, you can't tell slow from stuck. This is still to be fixed in the code.
- **The model has no memory.** Every call has to include the whole conversation so far.
- **"Passed" doesn't mean right.** In a logged Wipro run, the model described a DEPI of 1.09 as depreciation being *higher*. A DEPI above 1 means the depreciation rate *slowed down*. The check passed because the number itself was copied correctly. Prompt v2 now spells out what each ratio means.

## Setup

1. Create a conda environment and install the packages:

   ```bash
   conda create -n red-flag-lab python=3.11
   conda activate red-flag-lab
   pip install openai python-dotenv pandas jupyter
   ```

2. Create a file called `.env` in the repo root with your NVIDIA API key:

   ```
   NVIDIA_API_KEY=...
   ```

3. Open `Red_Flag_Lab.ipynb` and run it from top to bottom.

`.env` and `logs/` are in `.gitignore`. **Never commit the key.**

## Roadmap

- [x] **0.** Hand-coded core: data → pandas → M-score → backtest
- [ ] **1.** LLM explainer agent: checks, retry with feedback, logging **(in progress)**
- [ ] **2.** Retrieval: search annual-report PDFs, cite pages
- [ ] **3.** Scores as agent tools (MCP)
- [ ] **4.** PostgreSQL for runs and results
- [ ] **5.** Durable workflow with human approval
- [ ] **6.** Eval: the backtest as a test suite
- [ ] **7.** Production: FastAPI + Streamlit, Docker, CI
- [ ] **8.** Portfolio: case studies, demo, write-up

## Disclaimer

The output shows warning signs, not proof of fraud. This is not investment advice. It uses public company data only.
