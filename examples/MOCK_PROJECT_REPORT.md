# Lanternwake — Mock Project Report
## An illustrative example of a complete UGDC project report

> **This is a fictional example.** “Lanternwake” and all project details below are invented to demonstrate the expected level of clarity and depth. The report is not an official evaluation and does not establish an expected score.

| Project detail | Information |
|---|---|
| Project title | Lanternwake |
| Project ID | `lanternwake` |
| School year | 2026–2027 |
| Team members | Mira Chen, Arun Patel |
| Roles | Gameplay and systems programming; art, interface, and audio |
| Engine / tools | Unity, C#, Krita, Audacity |
| Target platform | Windows |
| Build version | 1.0.0 — submitted build |
| Repository | `https://github.com/example/lanternwake` *(illustrative placeholder)* |
| Playable build | `https://example.com/lanternwake-build` *(illustrative placeholder)* |
| Report date | 2027-05-20 |

---

## 1. Project at a glance

### The one-sentence idea

*Lanternwake* is a short exploration-puzzle game in which the player guides a small light through a dark, abandoned greenhouse by redirecting beams between reflective objects.

### Short description

The player enters a greenhouse after its power system has failed. A portable lantern is the only source of light. By rotating mirrors, opening shutters, and activating a handful of dormant devices, the player gradually illuminates the greenhouse and discovers what happened to the caretaker.

The game is designed around observation and deliberate interaction rather than combat or time pressure. Its central pleasure is seeing a dark space become understandable as the player learns how light travels through it.

### The experience we wanted to create

We wanted the player to feel curious, calm, and slightly uneasy. The greenhouse should initially appear confusing, but each solved interaction should make the space more legible. We wanted the environment itself to communicate progress: the player should see the results of their actions rather than rely on a large checklist.

### The experience we delivered

The submitted build contains one compact greenhouse divided into three connected spaces. The player can redirect light, activate three environmental mechanisms, read short notes, and reach a final room that provides a clear conclusion. The project does not contain the originally imagined outdoor garden or additional endings. Those ideas were removed to keep the central puzzle experience complete.

---

## 2. The Foundry brief and our interpretation

### Our interpretation

We interpreted “one clear experience” as a single, contained exploration puzzle. Rather than build a large world, we focused on one location and a small number of interactions that combine in different ways.

### Our scope

The initial concept included several buildings, a day-night cycle, a collection system, and multiple endings. During prototyping, we found that these features did not strengthen the central light-redirection mechanic. We reduced the project to one greenhouse with three connected spaces and one intended conclusion.

This smaller scope allowed us to spend more time on interaction feedback, lighting readability, and making the puzzle rules consistent.

### Our definition of complete

A complete session begins at the greenhouse entrance, allows the player to restore power to all three spaces, and ends when the central glasshouse opens and the final note is discovered. The player can then return to the title screen.

---

## 3. Concept and creative direction

### Origin of the idea

The original idea came from a sketch of a greenhouse at night. We were interested in the contrast between a space that is normally associated with growth and warmth and a space that feels abandoned when it is dark.

We then explored whether light could be both the main visual language and the main interaction system. The mirror mechanic became the simplest way to make that idea playable.

### Design pillars

1. **Light communicates progress.** Solving a puzzle should visibly change the environment.
2. **Observation before instruction.** Players should be able to infer most interactions from shape, placement, and light.
3. **Small space, meaningful detail.** Each room should introduce or combine a useful idea rather than exist only to increase playtime.

### Identity and references

The visual direction uses muted greens, dark glass, warm amber light, and simple geometric silhouettes. We looked at photographs of conservatories and botanical greenhouses for material and plant references. We did not reproduce a specific game's environment or interface.

The audio direction is restrained. The greenhouse has a low ambient hum, with distinct mechanical sounds when a mirror locks into place or a shutter opens. We avoided continuous music during puzzles because it made subtle interaction sounds harder to notice.

### Intended audience and player experience

The project is intended for players who enjoy short exploration and environmental puzzles. It does not assume that players have experience with complex puzzle games. The first interaction introduces the mirror rule in a safe space before later rooms combine it with shutters.

---

## 4. Gameplay and player experience

### Core gameplay loop

1. **Observe the room.** The player identifies a dark device, a mirror, and a visible light source.
2. **Adjust the environment.** The player rotates a mirror or opens a shutter.
3. **Read the result.** A beam changes direction and may activate a device.
4. **Use the new state.** The activated device opens a route or illuminates a new area.

### Controls and interaction

| Input | Action | Context / notes |
|---|---|---|
| WASD | Move | Standard movement |
| Mouse | Look | Camera direction |
| E | Interact | Used near mirrors, shutters, and notes |
| Escape | Pause | Opens the pause menu |
| F | Toggle lantern | Changes the portable lantern state |

### Main mechanics and systems

**Mirror rotation**

- **Purpose:** Redirect a beam of light toward a receiver.
- **Player-facing behaviour:** A nearby mirror displays a subtle interaction outline. Pressing E rotates it by a fixed angle.
- **Rules:** Each mirror has four stable orientations. A beam activates a receiver when it intersects the receiver's marked surface.
- **Relationship to the core idea:** It makes light a physical puzzle language.
- **Current state:** Complete.

**Shutters**

- **Purpose:** Control which parts of the greenhouse receive light.
- **Player-facing behaviour:** The player opens or closes a shutter with a nearby switch.
- **Rules:** A shutter blocks or reveals a beam path. Its state is visible from the room.
- **Relationship to the core idea:** It combines with mirrors to create slightly more involved puzzles.
- **Current state:** Complete.

**Environmental notes**

- **Purpose:** Give context to the greenhouse and its caretaker.
- **Player-facing behaviour:** Interacting with a note opens a readable panel.
- **Rules:** Notes are optional and do not block puzzle progression.
- **Relationship to the core idea:** They add narrative texture without interrupting the central activity.
- **Current state:** Complete.

### Progression, challenge, and pacing

The first room contains one mirror and one receiver. The second room introduces a shutter. The final room combines both interactions. This sequence teaches one rule at a time and then asks the player to apply the rules together.

There is no timer. We wanted players to experiment without feeling punished for observing the environment. The challenge comes from understanding the light paths, not reacting quickly.

### Beginning and ending

The game begins with the player outside the dark greenhouse. A short opening sequence establishes the lantern and the locked entrance. The first room introduces mirror rotation. After the third room is powered, the central glasshouse opens and the player finds a final note. A title-screen return option marks the end of the intended experience.

---

## 5. Art, sound, writing, and presentation

### Visual direction

The greenhouse uses dark green structural materials, fogged glass, and warm amber light. The main interaction objects have clear silhouettes so they remain readable against the environment. Important receivers use a brighter edge highlight when the player approaches.

The interface uses a restrained palette and short labels. We avoided a large HUD because the environment already communicates most of the information the player needs.

### Audio direction

The ambient track is a quiet mix of wind, distant glass movement, and low machinery. Interaction sounds are short and distinct. The mirror rotation sound plays only when the mirror reaches a valid orientation, while the receiver activation sound confirms success.

### Writing and world

The narrative is delivered through three optional notes. They imply that the caretaker was trying to preserve a rare plant after the greenhouse's power failed. The notes do not explain every detail; the environment is intended to carry part of the story.

### Interface and feedback

The player receives a small interaction prompt when close to an object. A mirror briefly flashes when it reaches a valid orientation. When a receiver activates, nearby lamps illuminate and a mechanical sound plays. The pause menu contains Resume, Controls, and Return to Title.

### Visual evidence

![Opening greenhouse view](../assets/mock/lanternwake-opening.png)

*Figure 1 — Illustrative placeholder: the first room establishes the dark greenhouse and the portable lantern.*

![Mirror puzzle](../assets/mock/lanternwake-mirror.png)

*Figure 2 — Illustrative placeholder: the mirror and receiver show the central interaction.*

![Final glasshouse](../assets/mock/lanternwake-ending.png)

*Figure 3 — Illustrative placeholder: the final room shows the environmental change created by the player's actions.*

---

## 6. Technical implementation

### Technology and project structure

The project was built in Unity using C#. Scripts are separated by responsibility: player movement, interaction detection, mirror state, shutter state, receiver logic, and UI. Scene objects use descriptive names and relevant components are grouped under room-level parent objects.

### Important systems

| System | Responsibility | Implementation summary | Status |
|---|---|---|---|
| Player controller | Movement and camera | Character controller with separate camera look logic | Complete |
| Interaction detector | Find nearby interactables | Short-range raycast from camera centre | Complete |
| Mirror controller | Rotate mirror | Four-state orientation with visual feedback | Complete |
| Beam logic | Determine light path | Ray-based checks between source, mirror, and receiver | Complete |
| Shutter controller | Block or reveal beam | State-driven animation and collider update | Complete |
| Receiver | Activate environmental devices | Checks whether a valid beam reaches its target | Complete |
| Note interface | Display optional text | UI panel with close action | Complete |

### Technical decisions

**Fixed mirror orientations**

- **Problem:** Free rotation made it difficult to tell when a beam was aligned.
- **Options considered:** Continuous rotation or fixed orientation steps.
- **Decision:** Four fixed orientations.
- **Reason:** The puzzle is about observing and selecting a path, not fine mouse aiming.
- **Trade-off:** Some possible beam directions are unavailable, but the interaction is more readable.

**Separate interaction and puzzle logic**

- **Problem:** Each interactable initially contained its own input checks.
- **Options considered:** Keep per-object input or use a shared interaction interface.
- **Decision:** A shared interaction interface.
- **Reason:** It made input handling consistent and reduced duplicated logic.
- **Trade-off:** The interface required a small amount of additional setup for each interactable.

### Reliability and testing

The submitted build was tested on two Windows desktop configurations. The team completed five full playthroughs and tested each mirror orientation in all three rooms. We also tested pausing and returning to the title screen during each room.

This testing does not prove compatibility with every Windows device. It represents the checks performed before submission.

### Performance and limitations

The build ran consistently on the two tested configurations. The greenhouse uses baked lighting for most static objects. Dynamic light sources are limited to the player's lantern and a small number of puzzle effects.

A known limitation is that the game has only one environment and does not support remappable controls.

---

## 7. Development process

### Milestones

| Milestone | Intended result | Actual result | Date / period |
|---|---|---|---|
| Concept | Establish light-based puzzle idea | One greenhouse and mirror mechanic selected | September |
| Prototype | Test beam redirection | Fixed mirror states proved clearer | October |
| Core implementation | Build three connected rooms | All rooms and receiver logic completed | November–January |
| Content and polish | Add art, audio, notes, and feedback | Most planned details completed | February–March |
| Testing and release | Prepare stable build | Windows build tested and submitted | April |

### What changed during development?

The largest change was reducing the number of environments. The original plan included an outdoor garden and a second building. During the prototype stage, we found that the additional spaces did not introduce new interaction ideas. They would have increased asset work without improving the central experience.

We also removed a timed challenge. Early tests showed that the timer encouraged players to rush through the environment rather than observe it. Removing it made the experience more consistent with the intended calm, investigative tone.

### Challenges and solutions

| Challenge | Effect on the project | Response / solution | Outcome |
|---|---|---|---|
| Beam direction was hard to read | Players could not predict mirror results | Added a visible beam preview when interacting | Puzzle outcomes became easier to understand |
| Free rotation was imprecise | Players spent time aligning angles | Changed mirrors to four fixed orientations | Interaction became more deliberate |
| Dark scenes hid interactables | Players missed important objects | Added restrained edge highlights and light cues | Important objects became easier to identify |
| Scope was too large | Art and puzzle work fell behind | Removed the second environment and timer | The submitted experience became complete |

### Key decisions

The most important production decision was reducing scope. We chose to finish three connected rooms rather than leave a larger world incomplete. We also chose not to add a scoring system because it did not support the intended experience.

---

## 8. Team and contributions

| Team member | Role | Specific contribution |
|---|---|---|
| Mira Chen | Gameplay and systems programming | Player controller, interaction interface, mirror logic, beam checks, receiver and shutter systems |
| Arun Patel | Art, interface, and audio | Environment models, material direction, interaction prompts, note interface, sound effects, and ambient audio |

Both members reviewed puzzle layouts and tested the complete build. The table separates primary responsibilities; it does not imply that either member worked only within one area.

---

## 9. Assets, licences, and credits

| Asset / contribution | Creator / source | Licence or permission | Use in project |
|---|---|---|---|
| Greenhouse environment models | Team-created | Original work | Main environment |
| Ambient wind recording | Example Audio Library | CC0 *(illustrative)* | Background ambience |
| UI typeface | Example Font Foundry | OFL *(illustrative)* | Interface text |

The entries above are illustrative placeholders. A real report must identify the actual creator, source, licence, and usage terms for every third-party asset that requires attribution.

---

## 10. Final build and handoff

- **Build version:** 1.0.0
- **Platform:** Windows 10/11
- **Launch instructions:** Extract the downloaded archive and launch `Lanternwake.exe`.
- **Controls:** Listed in the title screen's Controls panel and in the repository README.
- **Repository:** `https://github.com/example/lanternwake` *(illustrative placeholder)*
- **Download:** `https://example.com/lanternwake-build` *(illustrative placeholder)*
- **Known issues:** Controls cannot be remapped; no macOS build is included.
- **Save data / configuration notes:** The game does not require persistent save data. Progress is contained within the current session.

### A first-time player's path

Launch the executable, select New Game, and follow the greenhouse entrance. The first mirror interaction demonstrates the core mechanic. Complete the three connected spaces, read any optional notes, and enter the final glasshouse. Use Return to Title after the ending sequence to close the session.

---

## 11. Self-review against the Foundry rubric

| Category | What we believe is strongest | What remains weaker or incomplete |
|---|---|---|
| Completion & Delivery | The three-room experience has a clear beginning and ending, and the submitted Windows build launches. | No macOS build is available. |
| Polish & User Experience | Fixed mirror states and interaction feedback make the central mechanic readable. | Controls cannot be remapped, and one prompt could be clearer. |
| Core Experience & Design | Each room builds on the same light-redirection idea. | The final room could offer a more varied application of the mechanic. |
| Creative Direction & Identity | The greenhouse setting and light-based interaction support one another. | The narrative remains intentionally brief. |
| Technical Craft & Reliability | Puzzle logic is separated into understandable systems and the tested build was stable. | The project has limited automated testing. |
| Presentation & Handoff | The build, controls, and launch path are documented. | A macOS build and additional accessibility options are not included. |

### What evidence should judges pay attention to?

The mirror interaction in the first room demonstrates the central mechanic. The final room shows how the mirror and shutter rules combine. The pause menu and interaction prompts demonstrate the interface approach. The repository's `Scripts/Interaction` and `Scripts/Puzzles` folders contain the main interaction and puzzle systems.

---

## 12. Reflection and next steps

### What worked especially well?

Reducing the scope improved the finished experience. The mirror system became easier to understand after changing to fixed orientations, and the environmental lighting gave players visible confirmation when they solved a puzzle.

### What did not work as intended?

The original free-rotation prototype was less readable than expected. The timed challenge also conflicted with the intended pace. Both were removed rather than kept as unfinished features.

### What would we change with more time?

We would add remappable controls, improve accessibility options for brightness and text size, and create a second puzzle variation that uses the same systems without expanding the environment significantly.

### What did the team learn?

We learned that a mechanic can be technically functional but still difficult to understand. Visual feedback and predictable interaction rules were as important as the underlying beam logic. We also learned to test the central mechanic before committing to a large amount of environment work.

### Final reflection

*Lanternwake* is a small project built around one interaction and one location. Its strongest result is not its size, but the way its light mechanic, environment, and pacing support the same experience. The finished build is narrower than the original concept, but it is more complete and more coherent because of that decision.

---

*End of illustrative mock report. Replace every fictional detail and placeholder link with verified project information before using this structure for an actual submission.*
