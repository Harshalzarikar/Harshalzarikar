<p align="center">
  <img src="https://avatars.githubusercontent.com/u/92502296?v=4" width="112" alt="Harshal Zarikar" />
</p>

<h1 align="center">Harshal Zarikar</h1>

<p align="center">
  <strong>AI engineer.</strong> I build products people can talk to, search, and trust.<br/>
  Real-time voice · retrieval with citations · multi-agent workflows
</p>

<p align="center"><a href="https://vocal-frontend-hmmu.onrender.com/"><strong>Live demo</strong></a> &nbsp;·&nbsp; <a href="https://lnkd.in/p/dRYuWikT"><strong>RAG post</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/harshal-zarikar-182536209/"><strong>LinkedIn</strong></a></p>

---

I ship Python services and React front ends that have to survive a real user: live audio, answers that cite a source, and tools the model is only allowed to call when the input checks out. Open to full-time roles and contract work.

## Featured work

### [Custom Voice Agent](https://github.com/Harshalzarikar/custom-voice-agent)

A browser desk you can talk to. One agent answers from a document. Another books a hospital visit: it checks open times, waits for a name and a 10-digit phone number, encrypts that number, and will not give the same slot to two patients.

A recorded booking call is in the repo, with per-turn latency from speech end to the first audio of the reply. Barge-in cancels audio already in flight. A misheard phone number is refused instead of saved.

[Live demo](https://vocal-frontend-hmmu.onrender.com/) · `LiveKit` `Deepgram` `Groq` `FastAPI` `React` `WebRTC`

### [Quantitative Finance RAG](https://github.com/Harshalzarikar/finance-rag)

Ask a question over quantitative finance papers and get an answer that cites the passage, or a refusal when nothing is relevant enough. PDFs are parsed with layout awareness, split into parent and child chunks, and retrieved with keyword search fused with vectors, then reranked.

Tenants stay isolated across the database, the vector store, and a semantic cache, so one firm cannot be served another firm's answer.

[Architecture walkthrough](https://lnkd.in/p/dRYuWikT) · `FastAPI` `Qdrant` `Postgres` `Redis` `React`

### [Sales email agent](https://github.com/Harshalzarikar/sales-agent)

Inbound sales mail runs through a small team of agents: classify it, research the company, draft a reply grounded in that research, then pass a verifier that can send the draft back for another pass. Spam stops. Complaints take a different path.

`LangGraph` `FastAPI` `React` `Docker` `GitHub Actions`

## More work

| | |
| --- | --- |
| [**Interview assistant**](https://github.com/Harshalzarikar/interview_assistant) | Live voice mock interviews. After the call, a report scores communication, technical depth, problem solving, clarity, and confidence. |
| [**VoiceAI**](https://github.com/Harshalzarikar/voice-agent) | Earlier voice platform where each agent keeps its own personality. [Demo](https://voice-agent-1-cvzd.onrender.com/) · Django, FastAPI, React. |

## Open source

### [AI Connect](https://github.com/tensorpass/aiconnect/pull/89)

Chrome on Android with Desktop site on sends a Linux computer's user agent, so the install route offered the Chrome Web Store. A phone cannot add that extension. [Pull request #89](https://github.com/tensorpass/aiconnect/pull/89) was merged into [tensorpass/aiconnect](https://github.com/tensorpass/aiconnect): the route reads `navigator.platform`, which Android Chromium freezes to `Linux armv81`, and offers the TensorPass app. Linux computers and Chromebooks still get the Web Store.

## Stack

| | |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **Services** | FastAPI, Django, Postgres, Redis, Qdrant |
| **AI** | LiveKit, Deepgram, Groq, LangGraph, hybrid RAG, tool calling |
| **Product** | React, Vite, Docker, GitHub Actions, Render |

## Contact

[Live demo](https://vocal-frontend-hmmu.onrender.com/) · [RAG post](https://lnkd.in/p/dRYuWikT) · [LinkedIn](https://www.linkedin.com/in/harshal-zarikar-182536209/)
