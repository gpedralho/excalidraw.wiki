# Excalidraw

---

## Introduction

Excalidraw is an open-source, web-based virtual whiteboard application designed for creating hand-drawn style whiteboard diagrams. Launched in January 2020, it quickly became one of the most popular diagramming tools in the developer and design communities, thanks to its simplicity, aesthetic charm, and powerful collaborative features.

## Impact

Excalidraw has achieved significant industry adoption. It is embedded and actively used by major companies and platforms including Google Cloud, Meta, CodeSandbox, Obsidian, Replit, Slite, Notion, and HackerRank, among many others.

The project has accumulated over 120,800 GitHub stars and 13,232 forks, making it one of the most popular open-source diagramming tools.

Adoption highlights:

- 120.800+ GitHub stars
- 13.232+ forks
- Integrated by Google Cloud, Meta, Notion, Replit, and more
- 4.713 issues (2.126 open / 2.587 closed)
- 770 open pull requests

## What is it suitable for?

Excalidraw excels at informal, expressive, collaborative sketching. It is particularly well suited for:

- System and software architecture diagrams
- Flowcharts and process flows (with dedicated flowchart support added in v0.18.0)
- Collaborative brainstorming and real-time whiteboarding
- Quick UI wireframing and mockups
- Network diagrams, infrastructure diagrams, and data models
- Embedding in third-party apps (via React component or iframe)
- AI-powered diagram generation via MCP server integration with tools like Claude

Its hand-drawn aesthetic makes it particularly attractive in situations where a rough, exploratory sketch is more valuable than a polished diagram, such as early design discussions, technical interviews, or team planning sessions.

## Technologies Involved

### Core Stack

**Language**: TypeScript

**UI Framework**: React

**Drawing Library**: Rough.js (responsible for the signature hand-drawn aesthetic)

### Platform & Deployment

**Primary**: Web-based (browser, no install required)

**VS Code Extension**: full editor integration

**MCP Server**: for AI agent integration (Claude, ChatGPT, etc.)

**Self-hostable**: can be deployed locally with `npm start`

*Can be embedded in any React application*

## Project Phase

Excalidraw is in active feature development. The v0.18.0 release alone introduced a substantial number of new features, demonstrating a clear product vision and ongoing investment.

Major features added in v0.18.0:

- Command palette
- Multiplayer undo / redo
- Flowchart support
- Elbow arrows
- Scene search
- Image cropping
- Element linking
- Extended font support (Chinese, Japanese, Korean)
- Text element wrapping
- Font subsetting for SVG export

*The surrounding ecosystem is also expanding: the Excalidraw MCP server was launched in 2026, enabling AI agents to generate and manipulate diagrams programmatically.*

### Issues and Challenges

- Large number of open issues (~2,000+)
- Many open pull requests (~700+)
- Feature requests and bug reports continuously growing

This suggests:

- High usage
- But also potential backlog management challenges

---

## Project Maintainability Status

### Overall Assessment

We would rate the maintainability of Excalidraw as:

- **B (Very Good)**

The project is well-structured and actively maintained, but there are areas that could be improved to reduce effort in maintaining and extending it.

### Detailed Evaluation (Likert Scale 1–5)

| Artefact | Rating | Justification |
| --- | --- | --- |
| Documentation | 4/5 | Good README and contribution guides, but lacks deeper architectural documentation |
| Source Code | 4/5 | Clean, modular TypeScript code, but complex in some areas |
| Issue Tracking | 3/5 | Many open issues, not all well-prioritized |
| Community Support | 5/5 | Active community and contributors |
| Testing | 3/5 | Testing exists but could be expanded |
| CI/CD & Tooling | 4/5 | Modern development practices in place, but could be further optimized |

### Analysis of Maintainability

#### Strengths

- Use of TypeScript improves readability and reduces bugs
- Component-based architecture (React) improves modularity
- Strong community ensures quick feedback and contributions
- Active development keeps the project up-to-date

#### Weaknesses

- High number of open issues → harder to prioritize work
- Some parts of the codebase are complex (drawing logic, collaboration features)
- Lack of deep architectural documentation
- Testing coverage could be improved


### Suggested Improvements

| Artefact | Suggested Improvements |
|----------|------------------------|
| Documentation | Add architectural diagrams to better explain system design (e.g., system design overview) <br/> Improve onboarding guides for new contributors |
| Source Code | Improve comments in complex parts of the codebase<br/> Reduce complexity in critical logic areas where possible |
| Issue Tracking | Improve labeling and prioritization of issues <br/> Close outdated or inactive issues to reduce noise |
| Community Support | Add clearer guidance for new contributors (e.g., “good first issues” and “help wanted” issues)<br/> Improve triage process for issues and pull requests to ensure faster responses |
| Testing | Increase automated test coverage<br/> Expand regression testing to catch more issues earlier |
| CI/CD & Tooling | Add more automated checks in the CI pipeline (e.g., regression tests)<br/> Improve CI/CD documentation for contributors <br/> Reduce CI execution time to speed up feedback during development |


### Final Maintainability Verdict

Excalidraw is a **well-engineered and mature open-source project**, with:

- Strong community support
- Modern technologies
- Continuous development

However, its **scale and popularity introduce complexity**, especially in issue management and code maintainability.

With targeted improvements, it could reach an **A-level maintainability rating**.