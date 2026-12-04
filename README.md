# Hephaestus Foundry — UGDC Evaluation & Recognition

> **A game is more than the sum of its features. It is the experience those features create.**

This repository is the public record of how the Unity Game Development Club evaluates its games, documents its decisions, and recognises the work that defines each school year.

It brings the Foundry's judging philosophy into one place: the standard used to assess a finished project, the separate process used to select **Game of the School Year**, and the reports that preserve the reasoning behind every result.

The goal is not to make every game look alike. It is to make every evaluation fair, understandable, consistent, and grounded in what players can actually experience.

---

## The collection

| Document | What it represents |
|---|---|
| [The Evaluation Standard](docs/PROJECT_RUBRIC.md) | The six-category, 100-point project rubric, including every scoring requirement and point-level anchors |
| [Game of the School Year](docs/HALL_OF_FAME_SELECTION.md) | Eligibility, judging principles, selection dimensions, tie-breaking, and the Hall of Fame decision |
| [Project Evaluation Form](templates/PROJECT_EVALUATION_TEMPLATE.md) | The judge-facing scorecard for one submitted game, with evidence and comments for every category |
| [Hall of Fame Evaluation Form](templates/HALL_OF_FAME_EVALUATION_TEMPLATE.md) | The judge-facing comparison and recommendation form for the annual distinction |
| [Project Report Template](templates/PROJECT_REPORT_TEMPLATE.md) | The report format used to introduce a game, explain its design, and document its development |
| [Mock Project Report](examples/MOCK_PROJECT_REPORT.md) | A fully written illustrative report showing the intended depth, structure, and level of detail |

## Two decisions. Two different questions.

### 1. Project evaluation — how well does the game deliver its own idea?

Every project is assessed against the same six lenses:

| Category | Points |
|---|---:|
| Completion & Delivery | 20 |
| Polish & User Experience | 25 |
| Core Experience & Design | 20 |
| Creative Direction & Identity | 15 |
| Technical Craft & Reliability | 15 |
| Presentation & Handoff | 5 |
| **Total** | **100** |

The rubric measures the quality of the submitted experience in the context of its own ambition. A small, finished puzzle can earn a stronger result than a large, unfinished adventure. Genre, team size, engine, art style, and feature count are not scoring categories.

### 2. Game of the School Year — which project most deserves the annual distinction?

The Hall of Fame is a separate recognition decision. The project rubric provides important evidence, but the award also considers distinction, identity, lasting impression, and how convincingly the finished work represents the year. The annual selection framework is documented separately so that judges can explain both the score and the final choice.

A high project score is meaningful evidence, not an automatic title. Equally, the Hall of Fame decision does not rewrite or inflate a project's official rubric score.

---

## The Foundry brief

**Build a small game. Make every detail count.**

Create a simple, complete game that gives a player one clear experience. The genre, theme, mechanics, art direction, and tools are yours to choose. The challenge is to make the idea understandable, enjoyable to interact with, technically dependable, and polished from the first screen to the final moment.

A focused puzzle, short arcade challenge, tiny narrative, experimental toy, or exploration piece can all succeed. There is no required feature list. Deliberate choices and their execution matter more than scale.

### The prompt and the rubric

The Foundry brief is intentionally open-ended. It is not a hidden checklist and it does not prescribe a genre, mechanic, theme, or minimum feature count. It gives teams room to choose a manageable idea and asks them to deliver that idea with care.

The rubric evaluates the result of that prompt:
- **The prompt defines the creative freedom:** teams choose what experience they want to make.
- **The rubric defines the quality standard:** judges examine how well that chosen experience works.
- **The report explains the decisions:** teams communicate what they intended, what they built, what changed, and what they learned.

A project is not penalised for choosing a small scope. It is assessed on whether that scope is coherent, complete, and well realised. A team should not add a boss, multiplayer, a large map, dialogue, or elaborate systems merely because those features appear in other games.

---

## Official records and repository structure

```text
.
├── README.md
├── docs/
│   ├── PROJECT_RUBRIC.md
│   └── HALL_OF_FAME_SELECTION.md
├── templates/
│   ├── PROJECT_EVALUATION_TEMPLATE.md
│   ├── HALL_OF_FAME_EVALUATION_TEMPLATE.md
│   └── PROJECT_REPORT_TEMPLATE.md
└── examples/
    └── MOCK_PROJECT_REPORT.md
```

The evaluation forms are working documents for judges. Completed forms and reports can be stored alongside them in the club's chosen year/project folders. The website's public data is maintained separately in its JSON files; the written GitHub evaluations provide the detailed reasoning and evidence linked from those records.

### Suggested archive convention

```text
evaluations/
└── 2026-2027/
    └── project-slug/
        ├── project-report.md
        ├── evaluation-01.md
        └── evaluation-final.md

hall-of-fame/
└── 2026-2027/
    ├── candidate-comparison.md
    ├── judge-evaluations/
    │   ├── judge-01.md
    │   └── judge-02.md
    └── final-decision.md
```

Use the same project ID as the website's `data/projects.json` and `data/evaluations.json` records. The website's numerical score and tier remain the official published score. The detailed Markdown report is the supporting record.

---

## Recognition tiers

| Score | Tier | Recognition |
|---:|:---:|---|
| 95–100 | S | Hall of Fame |
| 90–94 | A | Platinum |
| 80–89 | B | Gold |
| 70–79 | C | Silver |
| 60–69 | D | Bronze |
| Below 60 | F | Needs further work |

The tier describes the submitted work's current level of execution. It is not a judgement of a team's talent, potential, or value.

---

## The standard behind every score

- Judge the project it is, not the project another genre would be.
- Reward a finished, coherent experience over unfulfilled scale.
- Credit creative risks when they are meaningfully realised.
- Evaluate evidence in the submitted build, not promises or effort alone.
- Explain deductions with observable examples.
- Preserve historical evaluations under the rubric version used at the time.
- Keep the annual award distinct from the project's numerical evaluation.

**The point is to make something great — and to make the reasoning behind that recognition clear.**
