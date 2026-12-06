# AI Influence Level (AIL)

UNIHACK uses AI Influence Levels (AIL) to describe how much generative AI influenced the creation of a project, adapted from [Daniel Miessler's framework](https://danielmiessler.com/blog/ai-influence-level-ail).

## Scale

| AIL | Description |
| --- | --- |
| **0 — No AI** | No generative AI assistance. |
| **1 — Minor assistance** | Humans create the work; AI assists with small suggestions, explanations or corrections. |
| **2 — AI-assisted creation** | Humans create and direct the work; AI generates discrete parts. |
| **3 — AI-accelerated creation** | Humans define the detailed approach; AI produces substantial parts of the work. |
| **4 — AI-led implementation** | Humans define the idea and requirements; AI leads the detailed design or implementation. |
| **5 — AI-generated work** | Humans give a broad objective; AI determines the approach and produces most of the work. |
| **6 — AI-autonomous creation** | AI independently initiates, plans and creates the work. |

## Disclosure

Declare the **highest AIL applicable to any part of your project or submission**, including permitted pre-event research. List the AI tools you used as part of your third-party materials declaration. You may optionally provide individual AILs, explanations or other context.

For example, if you wrote your backend yourself (AIL 0) but had AI implement your frontend from a feature brief (AIL 4), declare AIL 4. You could add “Backend: AIL 0; Frontend: AIL 4 (AI implemented the interface from our feature brief)” to distinguish the parts with different levels of AI involvement.

AIL concerns creation, not the use of AI in the finished application. For example, manually building a chatbot around a model API may be AIL 0; having AI implement the chatbot from your requirements may be AIL 4.

## Examples

| Area | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ideation | Own idea | Clarify concepts | Suggest alternatives | Synthesize specified research | Develop solution to chosen problem | Choose problem and idea on request | Independently initiate idea |
| Architecture | Own architecture | Explain libraries | Suggest design decisions | Elaborate specified architecture | Select architecture from requirements | Devise architecture from broad request | Independently initiate architecture work |
| Code | Hand-written | Explain errors | Generate functions | Generate code from detailed design | Implement features from requirements | Build app from broad request | Independently initiate and build features |
| Visuals | Own design | Suggest refinements | Generate individual assets | Produce designs from specifications | Lead visual design from brief | Devise and create visuals from broad request | Independently initiate visual work |
| Testing | Own testing | Explain failures | Generate individual tests | Implement specified test strategy | Lead testing and fixes | Devise and execute testing from broad request | Independently initiate testing and repairs |
| Pitch | Own pitch | Proofread | Draft individual sections | Produce content from detailed outline | Lead narrative from key facts | Devise and produce pitch from broad request | Independently initiate pitch work |

The [competition rules](rules.md) still apply, including the human demonstration and category prize statement requirements.
