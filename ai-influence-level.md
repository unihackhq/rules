# AI Influence Level (AIL)

## Why we ask

UNIHACK encourages experimentation with generative AI. We also want teams to be transparent about how their projects were created, so that judges and People's Choice voters can understand the work behind a submission.

The **AI Influence Level (AIL)** is a disclosure of the degree of influence generative AI had on creating a project. It is not a quality rating, a percentage of AI-generated code, or a determination of whether a team has broken the rules. A higher AIL does not automatically result in a scoring penalty.

This is UNIHACK's hackathon-specific adaptation of [Daniel Miessler's AI Influence Level framework](https://danielmiessler.com/blog/ai-influence-level-ail). Read this guide alongside [Section 3 of the Competition Rules](rules.md#section-3-ai-and-code-generation); the competition rules still apply at every level.

## The scale

| Level | Name | What it means |
| --- | --- | --- |
| **0** | No AI involved | The team created the work without generative AI assistance. |
| **1** | Minor AI assistance | The team created the work; AI assisted with small suggestions, explanations, proofreading, debugging or similarly limited refinements. |
| **2** | AI-assisted development | The team directed and substantially created the work, using AI to generate or extend discrete pieces such as functions, assets, text or tests. The team reviewed and integrated them. |
| **3** | AI-accelerated build | The team defined the detailed design, structure or implementation approach, and AI generated substantial parts of the work within that direction. The team actively guided and reviewed the result. |
| **4** | AI-led implementation | The team supplied the idea, goals and requirements; AI led most of the detailed design or implementation decisions, with the team iterating, testing or adjusting the result. |
| **5** | AI-generated work | The team gave AI a broad request or high-level objective; AI determined most of the concept or detailed approach, structure and production of the work, with limited independent human creation. |
| **6** | AI-autonomous creation | AI independently identified or initiated the work, chose its objective and substantially planned, created and evaluated it without meaningful human direction. |

The levels describe **who made the substantive decisions and produced the work**. A large amount of human review does not necessarily mean the AI contribution was minor; equally, using an AI tool frequently to request explanations does not automatically mean AI led the work.

Levels 2 to 5 cover progressively greater AI influence. The distinction between 5 and 6 is whether a human initiated the work through a request or whether the AI independently initiated that work.

## How to declare your AIL

1. Consider the work across your entire project and submission, including planning, architecture, development, design, media, testing and pitch preparation.
2. Identify the level that best describes how each relevant part was created, based on the scale and examples below.
3. Declare the **highest level that applies to any part** as your overall AIL. This is required. Do not average the levels, estimate a percentage, or base it solely on the codebase.
4. List the AI tools you used and the types of assistance they provided. You may also provide optional per-area levels, explanations for those areas, or additional overall context.

You do not need to complete an exhaustive breakdown of every component. Optional detail is encouraged when it helps explain a mixed approach, particularly if the overall AIL is driven by one part of the project.

For example, a team that chose its own idea (AIL 0), implemented its backend with minor debugging assistance (AIL 1), let AI lead the frontend implementation (AIL 4), and created its pitch with minor proofreading assistance (AIL 1) must declare **overall AIL 4**. The team may explain that its frontend and backend involved different approaches.

Both judges and eligible People's Choice voters will be able to see the declaration and any optional explanations submitted with it. Be accurate and honest; the overall level should reflect the work you actually submit, not the level you think will be best received.

If you are uncertain which level applies, review the examples, choose the closest description of your actual process, add context if useful, and ask an Organiser if you are still unsure. If your disclosure needs correcting after the deadline, contact an Organiser.

## Examples by project area

These examples are illustrations, not additional rules. The same scale applies across all project areas. In each area, **AIL 0** means no generative AI involvement.

### Ideation and research

| AIL | Example |
| --- | --- |
| 1 | The team chooses a problem and uses AI to clarify terminology or check its understanding. |
| 2 | AI suggests alternative ideas or research directions; the team evaluates them and develops its own concept. |
| 3 | The team selects the problem and defines a detailed research or ideation plan; AI substantially fills in the analysis or research synthesis. |
| 4 | The team picks a problem or target audience; AI leads the development of the proposed solution and its requirements. |
| 5 | The team asks AI to propose a hackathon project; AI chooses the problem, target audience and solution concept. |
| 6 | An AI agent independently identifies a new problem and initiates a project or substantive area of work to address it. |

### Architecture and planning

| AIL | Example |
| --- | --- |
| 1 | The team designs its architecture; AI explains a library or suggests a small improvement. |
| 2 | AI assists with individual architectural decisions or drafts an API contract the team reviews and integrates into its own plan. |
| 3 | The team defines the architecture and key technical decisions; AI produces much of the detailed implementation plan or interface design. |
| 4 | The team specifies what the application should do; AI selects its architecture, technical approach and plan. |
| 5 | AI receives a broad objective and devises substantially the whole architecture and implementation plan with minimal team direction. |
| 6 | The AI independently identifies an architectural objective and initiates and carries out a corresponding plan. |

### Code and implementation

| AIL | Example |
| --- | --- |
| 1 | AI helps diagnose an error, suggests syntax or provides small code completions while the team writes the code. |
| 2 | The team writes the application but uses AI to generate and integrate individual functions, components or utilities. |
| 3 | The team specifies the architecture, interfaces and implementation approach; AI writes substantial sections of the code under that guidance. |
| 4 | The team specifies the features; AI chooses how to implement most of them, with the team testing and iterating through prompts. |
| 5 | The team asks AI to build a broadly described application; AI devises the detailed implementation and produces almost all of the code. |
| 6 | An agent independently identifies, plans and implements functionality without the team having initiated or meaningfully directed that work. |

### UI, visual design and media

| AIL | Example |
| --- | --- |
| 1 | The team designs the interface or creates media; AI offers small colour, layout or editing suggestions. |
| 2 | AI generates individual icons, images, graphics or components according to the team's design brief, and the team integrates them. |
| 3 | The team defines the visual system, layout, accessibility requirements and content; AI produces substantial designs or media to those specifications. |
| 4 | The team describes the experience it wants; AI leads the visual design, layout and asset creation. |
| 5 | AI receives a broad request to create the visual identity or interface, devises its own approach and produces most of the result. |
| 6 | AI independently identifies the need for a new visual or media direction and creates it without meaningful human initiation or direction. |

### Testing and debugging

| AIL | Example |
| --- | --- |
| 1 | A team member asks AI to explain a stack trace or suggest a small fix. |
| 2 | AI generates individual tests or suggests fixes for issues the team has identified; the team reviews and applies them. |
| 3 | The team defines the expected behaviour, test strategy and cases; AI implements a substantial suite and assists with repairs. |
| 4 | The team sets quality goals; AI decides what to test and how to fix most of the issues discovered. |
| 5 | The team asks AI to test and repair the project; AI determines the verification approach, writes tests and makes fixes with limited direction. |
| 6 | AI independently identifies the need for a new testing effort, defines its goals and carries out testing and repairs autonomously. |

### Pitch, documentation and written submission

| AIL | Example |
| --- | --- |
| 1 | The team writes the pitch or documentation and uses AI to proofread or improve small parts of its wording. |
| 2 | AI expands individual sections or suggests draft slides and the team substantially writes, edits and integrates the content. |
| 3 | The team defines the detailed presentation structure and key points; AI produces much of the script, slides or supporting material. |
| 4 | The team supplies the project's key facts and message; AI leads the narrative, script or presentation design. |
| 5 | The team asks AI to produce a complete pitch or write-up from limited project context; AI determines the structure and creates most of the material. |
| 6 | AI independently initiates and produces a substantive written or presentation asset without meaningful human direction. |

**Important:** These presentation examples do not override the human demonstration requirement in Rule 2.7, the restrictions in Rule 3.3, or the substantive human-authorship requirement for category prize consideration statements in Rule 2.10. For those statements, minor proofreading and accessibility assistance are permitted, but the team's reasoning and substantive wording must be its own.

## Common questions

### Our project uses an AI model or API. Does that automatically increase our AIL?

No. AIL concerns AI's influence on **creating** the project and its submission, not simply whether the working application uses AI. If your team's work incorporates AI-generated code, assets or other material, assess that contribution to creation. Disclose AI APIs, models and other third-party materials used in the project, even where they do not affect its AIL.

Where a human demonstrates a genuinely functioning AI-powered application, showing its actual results is consistent with the human demonstration requirement. Generating a fake demonstration or substituting AI-produced footage for showing the project in action is not.

### What if we used AI for brainstorming before the hackathon?

Permitted pre-event planning and research may still influence the project. Include that AI contribution in your disclosure. Using AI to generate code, designs or other competition work in advance is not an exception to the pre-event work restrictions.

### Do we need to report standard non-generative tools?

AIL addresses generative AI influence. Ordinary non-generative compilers, formatters, spellcheckers and design tools do not by themselves increase a team's AIL. The usual licensing and third-party disclosure requirements still apply.

### Does a high AIL make us ineligible for prizes?

No. There is no automatic disqualification or predetermined score deduction based on a level alone. Judges use the published judging criteria and the context provided by the team; People's Choice voters express their own preferences. All entries must comply with the competition rules, regardless of their AIL.

_This guide forms part of the proposed UNIHACK 2027 Competition Rules (2027-rc.03)._
