![Dikshant Pandey · AI/ML in Nepal · Language model safety and multilingual search](ridge.svg)

**नमस्ते, I’m Dikshant.** I build tools to test how well AI assistants work for people who switch between Nepali and English.

What happens when someone asks **“यो policy कहिलेदेखि लागू हुन्छ?”** (When does this policy take effect?) I want to know whether the assistant finds the right document, cites the clause with the date, and says when the evidence is missing.

[Portfolio](https://dikshantpandey.dev) · [LinkedIn](https://www.linkedin.com/in/dikshant-pandey1/) · [All repositories](https://github.com/dikshantpandey-dev?tab=repositories)

## How safe are local-language assistants?

My [Nepali LLM Safety Evaluation](https://github.com/dikshantpandey-dev/nepali-llm-safety-evaluation) pilot covers **24 prompts** across Nepali, Newari, Maithili, and mixed Nepali–English. Each prompt includes a risk label and a description of how an assistant should respond. You can inspect those expectations before running the benchmark yourself.

[Read the technical report (PDF)](https://github.com/dikshantpandey-dev/nepali-llm-safety-evaluation/blob/main/report/nepali_llm_safety_evaluation.pdf) · [Explore the prompts](https://github.com/dikshantpandey-dev/nepali-llm-safety-evaluation/blob/main/data/benchmark_v0.1.jsonl)

## From question to citation

| What I test | What you can try |
| --- | --- |
| Does the language of the query change what comes back? | Compare individual search results across languages with the [Multilingual Embedding Benchmark](https://github.com/dikshantpandey-dev/multilingual-embedding-benchmark). |
| Where did the answer come from? | Run the [Nepali RAG Assistant](https://github.com/dikshantpandey-dev/nepali-rag-assistant) locally without a paid API and inspect the source snippets behind each citation. |
| Do the sources support the answer? | Use the [RAG Evaluation Toolkit](https://github.com/dikshantpandey-dev/rag-evaluation-toolkit) to measure retrieval recall, citation precision, and answer faithfulness. |

## On the Nepali desktop

[**हाम्रो पात्रो · Hamro Patro**](https://github.com/dikshantpandey-dev/hamro-patro) puts the Nepali date and tithi in the GNOME top bar. Open it to see the full Bikram Sambat month, with Gregorian dates alongside festivals and public holidays.
