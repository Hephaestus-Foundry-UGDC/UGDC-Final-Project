# Game of the School Year — Judge Evaluation

> **Candidate:** [Game title]  
> **Project ID:** [Exact website project ID]  
> **School year:** [YYYY–YYYY]  
> **Judge:** [Name]  
> **Date:** [YYYY-MM-DD]  
> **Build/version reviewed:** [Build/tag/commit/date]  
> **Official project evaluation:** [Score] / 100 · [Tier]  
> **Project evaluation report:** [URL]  
> **Project report:** [URL]  
> **Conflict of interest disclosed:** [No / Yes — describe only what is necessary]  
> **Eligible to score this candidate:** [Yes / Abstain]

---

## Candidate snapshot

**What the game is:**  
[Describe the experience in a few sentences, based on the submitted build.]

**What it sets out to achieve:**  
[Summarise the team's intended experience.]

**What the finished build actually delivers:**  
[Describe the result without relying only on the team's claims.]

**Most convincing achievement:**  
[Specific evidence.]

**Main limitation:**  
[Specific evidence.]

---

# The five Hall of Fame dimensions

Score each dimension from **0 to 5** using the published selection framework. Multiply the raw score by the factor to calculate the weighted score. Use whole-number raw scores only.

## 1. Finished experience and overall excellence

**Raw score:** [0–5] × 6 = **[ ] / 30**

| Raw | Standard |
|---:|---|
| 0 | No meaningful finished experience can be evaluated. |
| 1 | Basic idea visible; substantially incomplete or unreliable. |
| 2 | Central experience exists, but major gaps or roughness remain. |
| 3 | Complete and competent; clear strengths, notable limitations. |
| 4 | Strong, well-realised experience with few scope-relative weaknesses. |
| 5 | Outstanding finished experience, consistently convincing. |

**Evidence:**  
[Entry, core activity, conclusion, completeness, reliability, overall quality.]

**Judge's comment:**  
[Why does this score fit the build?]

## 2. Distinctive identity and creative conviction

**Raw score:** [0–5] × 4 = **[ ] / 20**

| Raw | Standard |
|---:|---|
| 0 | No recognisable identity or direction. |
| 1 | Direction hinted at but weakly expressed. |
| 2 | Some distinctive choices, not yet a convincing identity. |
| 3 | Clear identity with choices that support it. |
| 4 | Distinctive, coherent, convincingly realised direction. |
| 5 | Exceptional, memorable identity inseparable from the experience. |

**Evidence:**  
[Creative concept, mechanics, atmosphere, visual/audio direction, writing, interaction.]

**Judge's comment:**  
[What makes the game recognisable?]

## 3. Cohesion and quality of execution

**Raw score:** [0–5] × 4 = **[ ] / 20**

| Raw | Standard |
|---:|---|
| 0 | No coherent experience emerges. |
| 1 | Major parts feel disconnected; execution undermines the idea. |
| 2 | Some parts work, but inconsistency weakens the whole. |
| 3 | Generally cohesive and competently executed. |
| 4 | Design, presentation, interaction, and technical work reinforce one another. |
| 5 | Exceptionally intentional whole; each relevant part strengthens the experience. |

**Evidence:**  
[How do the game's parts work together?]

**Judge's comment:**  
[Explain the score with examples.]

## 4. Memorability and player impact

**Raw score:** [0–5] × 3 = **[ ] / 15**

| Raw | Standard |
|---:|---|
| 0 | No identifiable impression can be formed. |
| 1 | Difficult to recall beyond the basic premise. |
| 2 | One or two moments stand out; overall impression is limited. |
| 3 | Clear impression through idea, moments, or execution. |
| 4 | Memorable and gives players a strong reason to recall or discuss it. |
| 5 | Exceptional and lasting impression supported by the finished experience. |

**Evidence:**  
[Memorable moments, resolution, emotional/intellectual intent, observed response.]

**Judge's comment:**  
[Distinguish observed player response from personal interpretation.]

## 5. Representation of the Foundry year

**Raw score:** [0–5] × 3 = **[ ] / 15**

| Raw | Standard |
|---:|---|
| 0 | Cannot reasonably represent the year's work. |
| 1 | Limited connection to the year's body of work or standard. |
| 2 | Reflects some strengths, but weak case as defining example. |
| 3 | Credible representative of the year's work and standard. |
| 4 | Particularly strong example of the year's creativity, craft, and growth. |
| 5 | Exceptional defining work and compelling example to preserve. |

**Evidence:**  
[Explain how the game represents the year. Do not use popularity or team reputation as a substitute.]

**Judge's comment:**  
[Why is this a meaningful representative of the year?]

---

## Score calculation

| Dimension | Raw | Factor | Weighted |
|---|---:|---:|---:|
| Finished experience and overall excellence | [ ] | ×6 | [ ] / 30 |
| Distinctive identity and creative conviction | [ ] | ×4 | [ ] / 20 |
| Cohesion and quality of execution | [ ] | ×4 | [ ] / 20 |
| Memorability and player impact | [ ] | ×3 | [ ] / 15 |
| Representation of the Foundry year | [ ] | ×3 | [ ] / 15 |
| **Total** | | | **[ ] / 100** |

**Overall candidate score:** [ ] / 100

## Comparative judgement

**Compared with the other eligible candidates, this game stands out because:**  
[Evidence-based comparison. Identify specific strengths rather than saying only that it is “better.”]

**Its strongest claim to the title:**  
[The single most persuasive reason.]

**The strongest counterargument:**  
[What could reasonably lead the panel to select another candidate?]

**Would I recommend this project as the titleholder?** [Yes / No / Undecided]

**Recommendation rationale:**  
[Explain the recommendation.]

---

## Panel discussion record

**Points of agreement:**  
[Summarise shared observations.]

**Points of disagreement:**  
[Record substantive differences and the evidence behind them.]

**Further review needed:**  
[Specific build, report, or factual question; or None.]

**Final panel decision:** [Winner / Runner-up / Not selected / Deferred]

**Final decision rationale:**  
[The public-facing reason this game did or did not receive the distinction. Keep private deliberations and personal information out of the public citation.]

---

## Public award citation draft

> [Project title] is recognised as Game of the School Year for [specific achievement]. Its [distinctive quality] and [demonstrated execution] create an experience that [why it matters]. Among this year's eligible projects, it stands out because [clear comparative reason].

---

## Website winner-profile content record

The current `data/school-year-winners.json` structure uses these fields. The numerical Hall of Fame selection score is retained in the judge archive; the public winner JSON is focused on the award profile and the official project evaluation commentary.

- `id`: unique winner record ID, e.g. `winner-2026-2027`
- `schoolYear`: school year label
- `projectId`: exact project ID from `projects.json`
- `heroImage`: winner banner image path
- `award.title`, `award.announcedAt`, `award.citation`
- `recognition.summary`, `recognition.definingAchievement`, `recognition.distinction`, `recognition.judgesPerspective`
- `evaluationBreakdown`: six rubric-category commentary objects
- `team`: `name`, `role`, and project-specific `contribution`
- `retrospective`: `originalConcept`, `developmentProcess`, `challenges`, `keyDecisions`, `finalOutcome`
- `highlights`: `title`, `description`, and `image`

The official project score and tier are retrieved from `data/evaluations.json` by matching `projectId`. Do not put the Hall of Fame selection score into the project's rubric score.
