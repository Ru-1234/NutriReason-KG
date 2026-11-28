# NutriReason-KG — Demonstration Video (Iteration 2)

**Video:** [KRR.mov on Google Drive](https://drive.google.com/file/d/1Mpqh_K3ebIQO9KjlcuHim3WxUbskyMRz/view?usp=sharing)

Recorded demonstration of the end-to-end system (Iteration 2, AI-3001 KRR, Fall 2026),
as required by Section 6.3 of the Iteration 2 brief. The recording is stored externally
(Google Drive), not on Google Classroom.

## What the demo covers

- Launching the Streamlit app (`app/`) with the Groq LLM (`openai/gpt-oss-120b`, temperature 0).
- Asking domain questions and showing, for each answer:
  - the **retrieved KG context** (facts and reasoning paths from `retrieval/retriever.py`),
  - the **LLM response** (generated text),
  - the **supporting evidence**, labelled `explicit` (stored in the A-Box / T-Box) or
    `inferred` (derived by rules).
- A question with **insufficient graph evidence** (e.g. an unknown dish), where the
  retriever returns `unknown_item` / `sufficient=False` and the app does not invent facts.

Link-prediction outputs (`reasoning/`) are labelled **PREDICTION** and are never loaded
into the retrieval graph, so they never appear as confirmed facts in the app.

## How to reproduce

See the **Setup** and **Run** sections of [README.md](README.md): install
`requirements.txt`, copy `.env.example` to `.env`, add your own Groq API key, then
launch the app.

## Team

| Member | Roll no. | GitHub |
| --- | --- | --- |
| Muhammad Zamin | 24i-0002 | [zamin-muhammad](https://github.com/zamin-muhammad) |
| Romaisa Ishaq | 24i-0061 | [Ru-1234](https://github.com/Ru-1234) |
| Maham Anjum | 24i-0053 | [mahamanjum99](https://github.com/mahamanjum99) |
