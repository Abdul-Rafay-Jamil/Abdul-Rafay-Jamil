<!-- rafay-overview:v1 -->
![Abdul Rafay Jamil — Software Engineering student at FAST-NUCES Islamabad. AI, backend and full-stack development.](assets/rafay-terminal.svg)

**Open to software and AI engineering internships** · Islamabad, Pakistan · [LinkedIn](https://www.linkedin.com/in/abdul-rafay-jamil-64b0a0316/)

## Selected projects

### [IdeAxis](https://github.com/Abdul-Rafay-Jamil/IdeAxis) · Decision engine

Would a small change to a score reverse a recommendation? I built the API gateway and decision engine for our two-person project. The engine tests **14 changes to scores and weights** and flags recommendations that change as a result. · [My pull request](https://github.com/Abdul-Rafay-Jamil/IdeAxis/pull/8)

<details>
<summary>How I tested the system</summary>

I integrated four services and tested recovery on a local Kubernetes cluster using simulated scores. That let us check how the services handled failures independently of model output.

</details>

### [RAHBAR](https://github.com/Abdul-Rafay-Jamil/RAHBAR) · Policy search · Team contribution

I fixed a Redis cache bug that treated **“above” and “below”** as equivalent in policy questions. I also connected local embeddings to a hosted language model. · [My pull request](https://github.com/mominkhawaja-codes/rahbar-rag-kubernetes/pull/17)

<details>
<summary>What the retrieval test measured</summary>

On a 14-document index with 642 chunks, the team’s evaluation reported **94.29% Recall@5** for both clean queries and queries with seeded typos. This metric measures retrieval of relevant passages. Answer quality needs a separate evaluation.

</details>

### StudyBuddy · Collaborative learning

I built a Next.js app that turns course notes into quizzes, flashcards and a seven-day revision plan. Students can discuss questions in real time over WebSockets.

<details>
<summary>How the app fits together</summary>

I used TypeScript and Next.js for the app, Google OAuth for sign-in, Supabase for data and the Gemini API for study tools. I deployed it on Vercel.

</details>

I also contributed to [Civic Pulse](https://github.com/Abdul-Rafay-Jamil/Civic_Pulse), where operators review and prioritize AI-classified civic reports.

## Tools I use

| Area | Tools |
| --- | --- |
| AI & retrieval | Python, embeddings, hybrid search, ChromaDB, Gemini API |
| Backend & data | FastAPI, PostgreSQL, Redis, WebSockets |
| Web | TypeScript, React, Next.js, Supabase |
| Testing & delivery | Pytest, Docker, Kubernetes, GitHub Actions |

## Development metrics

![GitHub activity, language breakdown and animated contribution grid](assets/rafay-activity.svg)

[Repositories](https://github.com/Abdul-Rafay-Jamil?tab=repositories) · [Public pull requests](https://github.com/search?q=is%3Apr+is%3Apublic+author%3AAbdul-Rafay-Jamil&type=pullrequests) · [Connect on LinkedIn](https://www.linkedin.com/in/abdul-rafay-jamil-64b0a0316/)
