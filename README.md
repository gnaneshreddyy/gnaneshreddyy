<p align="center">
<img src="./header.svg" width="760" alt="Gnanesh Reddy, thinking: contemplating, resonating, reasoning, overthinking">
</p>

<p align="center">
Full stack and AI/LLM developer. 3rd-year CSE (AI &amp; ML) at VIT Vellore, class of 2028.<br>
<b>Looking for a Summer 2027 internship</b>, any duration, remote or on-site.
</p>

<p align="center">
<a href="mailto:gnaneshreddy0911@gmail.com">Email</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/gnanesh-reddy-7829252ba/">LinkedIn</a>
</p>

<!-- TILES: each tile is a link. Swap #under-the-hood for the project's repo or demo URL when you have one. -->
<p align="center">
<a href="#under-the-hood"><img src="./hackgrid.svg" width="470" alt="HackGrid: live auctions for hackathon teams, where a late bid adds time to the clock"></a>
<a href="https://fin-wise-self.vercel.app/"><img src="./finwise.svg" width="286" alt="FinWise: ask where your UPI money went, and code does the adding up instead of the AI. Opens the live app"></a>
<a href="#under-the-hood"><img src="./video-cursor.svg" width="286" alt="Video Cursor: animated maths and physics lessons, proved before they play"></a>
<a href="#under-the-hood"><img src="./cross-desk.svg" width="470" alt="Cross Desk: a code editor several people can type in at once"></a>
<a href="#under-the-hood"><img src="./edit-forensics.svg" width="470" alt="Document Edit Forensics: catches receipts and forms changed by an AI image editor"></a>
<a href="#under-the-hood"><img src="./governance-audit.svg" width="286" alt="AI Governance Audit: flags public road works whose cost falls outside the expected range"></a>
</p>

### Under the hood

<details>
<summary><b>HackGrid</b>: real-time auctions, decided by the server</summary>
<br>

Ran a live hackathon: 57 teams, 4 rounds, 1,737 accepted bids, about 203K API requests and 1.46M database transactions. Anti-snipe timers, quorum gating and transactional bid settlement all live on the server.

`Next.js` `Node.js` `Express` `Socket.IO` `Prisma` `PostgreSQL`
</details>

<details>
<summary><b>FinWise</b>: 100% grounded answers, up from 67%</summary>
<br>

Personal finance for UPI users. A deterministic engine computes the numbers and a tool-calling agent asks it for them. Any figure that can't be traced to the user's data is removed. Measured on a 21-question eval against the old prompt-stuffing version. Also has on-device OCR for payment screenshots, RAG over Indian finance guides, and anomaly detection.

`React` `Vite` `Tailwind` `Vercel Functions` `MongoDB` `Groq` `tesseract.js` `Vitest` &nbsp;[Open the app](https://fin-wise-self.vercel.app/)
</details>

<details>
<summary><b>Video Cursor</b>: a typed question becomes a checked lesson</summary>
<br>

Facts are proved with computer algebra. Slopes, lengths, areas and angles are measured from the drawing itself. Failed scenes go back to the model for repair, and "I'm lost here" adds an extra scene for that exact moment.

`Python` `Manim` `SymPy` `Gemini` `llama.cpp` `React`
</details>

<details>
<summary><b>Cross Desk</b>: edits merge, even across servers</summary>
<br>

Live cursors, version history and owner/editor/viewer roles in a VS Code-style editor. Saves combine with what's already in the database, so an edit Redis drops is picked up at the next save. Tested with real server processes, including a forced crash.

`TypeScript` `Yjs` `Monaco` `Socket.IO` `Node.js` `PostgreSQL` `Redis`
</details>

<details>
<summary><b>Document Edit Forensics</b>: 0.92 AUC, up from 0.65, on an unseen AI editor</summary>
<br>

Detects when an AI image editor has changed a field, such as the total on a receipt. Matched edits made without AI show how much of the signal comes from resizing or retyped text alone. The jump came from reading pages in full-resolution crops instead of shrinking them. Research in progress.

`Python` `PyTorch` `ResNet-18` `NumPy` `pandas` `pytest`
</details>

<details>
<summary><b>AI Governance Audit</b>: flags road works, then checks its own flags</summary>
<br>

Built on real government data: 7,868 works and 10,017 inspections. Flags are checked against independent quality-inspection records and Sentinel-2 satellite comparisons. The LightGBM cost model has calibrated 90% ranges (R² 0.83) and SHAP explanations.

`Python` `LightGBM` `SHAP` `DuckDB` `NetworkX` `Streamlit`
</details>

<details>
<summary><b>Toolbox</b>: everything else I use</summary>
<br>

**Languages:** C++, C, Python, JavaScript, TypeScript, Java<br>
**Frontend:** React, Next.js, Tailwind, GSAP, Shadcn<br>
**Backend:** Node.js, Express, Prisma, Socket.IO, JWT auth, REST APIs, Swagger/OpenAPI, serverless functions, zod<br>
**AI/LLM:** tool-calling agents, RAG, grounding checks, LLM evals, structured outputs (Pydantic), text-to-SQL<br>
**ML and data:** PyTorch, LightGBM, SHAP, pandas, DuckDB, NetworkX<br>
**Databases:** PostgreSQL, MongoDB, Redis, NeonDB, Firebase, Firestore, Supabase<br>
**Tools:** Git, Docker, Vite, Postman, Streamlit, Vitest
</details>

### Streaks and badges

<p align="center">
<img src="https://streak-stats.demolab.com?user=gnaneshreddyy&hide_border=true&border_radius=20&background=1C1C21&stroke=3A3A41&ring=FF4A1C&fire=FF4A1C&currStreakNum=E8E8E4&sideNums=E8E8E4&currStreakLabel=FF4A1C&sideLabels=E8E8E4&dates=A2A2A8" height="180" alt="GitHub contribution streak">
</p>

**Hacktoberfest Super Contributor**, with 6 accepted PRs. I also built Foodie App, which connects food donors with people in need.

[![Holopin badges earned by @gnaneshreddyy](https://holopin.me/gnaneshreddyy)](https://holopin.io/@gnaneshreddyy)

<br>

<p align="center">
<img src="./footer.svg" width="760" alt="Yeah, I Claude'd it.">
</p>
