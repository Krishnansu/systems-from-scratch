# Systems Lab --- Product Vision & MVP Specification

**Document type:** Product and engineering context\
**Status:** Agreed direction for MVP planning\
**Last updated:** 26 December 2026\
**Purpose:** Preserve the product objective, decisions, scope,
architecture, and implementation guardrails so future work can continue
consistently even if conversation context is lost.

------------------------------------------------------------------------

## 1. Why this document exists

This document is the working source of truth for the Systems Lab product
direction and its first MVP.

The project will likely span multiple conversations and implementation
sessions. This document must therefore be treated as durable project
context. Before making significant product or technical decisions,
consult it. If a later request appears to conflict with it, identify the
conflict and ask for confirmation rather than silently changing
direction.

This document captures decisions already made. It also distinguishes
those decisions from recommendations and future ideas that have not yet
been approved.

## 2. Product vision

### 2.1 Product name

**Systems Lab**

### 2.2 One-line description

An interactive engineering learning workspace that helps developers
understand software systems through structured lessons, visual
experiments, and practical knowledge checks.

### 2.3 Core promise

Systems Lab should help a learner:

1.  Understand how a system or technology works.
2.  Visualize its components and interactions.
3.  Experiment with its behaviour by changing inputs and configuration.
4.  Observe what happens when components fail or constraints change.
5.  Check whether they understood the concept.
6.  Revisit the material later.

The product should move beyond being a Markdown reader or a conventional
course website. Its distinctive value should come from connecting
high-quality technical explanations to visual, interactive experiments.

### 2.4 Product principles

-   **Content first:** Preserve the depth and accuracy of the existing
    Systems From Scratch curriculum.
-   **Learn by doing:** Add interactivity where it genuinely improves
    understanding.
-   **Visual understanding:** Use diagrams, animations, and simulations
    to explain system behaviour.
-   **Progressive complexity:** Start with understandable models and
    introduce complexity only when it serves the learning objective.
-   **Technical honesty:** Clearly explain what a simulation models and
    what it deliberately omits. Never present a simplified model as a
    production-accurate implementation.
-   **Personal continuity:** Preserve lesson progress, bookmarks, notes,
    and useful experiment configurations.
-   **Incremental delivery:** Build one complete and useful learning
    journey before expanding the platform.
-   **Avoid premature infrastructure:** Do not introduce backend
    services, databases, AI, or distributed architecture without a
    concrete MVP requirement.

## 3. Audience and initial product identity

### Agreed decision

The initial audience is **the product owner personally**. The
application should be designed cleanly enough that it could eventually
serve other engineers and learners, but the MVP is not being optimized
for public launch, multi-user usage, or community features.

### Implications

-   No authentication or account system is required for the MVP.
-   Local persistence is sufficient.
-   The interface should be polished and reusable, not a throwaway
    prototype.
-   Avoid building public-facing features before validating the personal
    learning experience.
-   Keep future extensibility in mind without implementing speculative
    infrastructure.

## 4. Existing learning material and source of truth

### 4.1 Canonical source

The existing **Systems From Scratch** repository is the source of truth
for curriculum content:

https://github.com/Krishnansu/systems-from-scratch

The repository contains a completed learning journey of approximately
164 lessons across software engineering and production systems topics.
It includes lesson material and supporting project documents such as the
roadmap, progress information, journal, and lesson template.

The existing material is valuable intellectual work. Systems Lab must
reuse it rather than recreate or casually rewrite it.

### 4.2 Agreed content strategy

**Preserve existing Markdown lessons and progressively enhance them with
interactive components.**

The original Markdown remains canonical. Systems Lab may generate
indexes, metadata, and derived content for the application, but it must
not create a competing manually maintained copy of the curriculum.

### 4.3 Content handling rules

-   Do not rewrite or migrate all lessons into a new authoring format
    for the MVP.
-   Preserve original Markdown files.
-   Preserve headings, prose, code blocks, tables, links, exercises,
    reflection questions, and other useful lesson structure.
-   Use stable lesson identifiers and map them to source files.
-   Generate application-friendly indexes or metadata from the
    repository.
-   Interactive enhancements should be optional additions associated
    with a lesson or a stable section anchor.
-   If an enhancement is missing or fails to load, the original lesson
    must remain readable.
-   Keep source paths and, where practical, source revision information
    so rendered content can be traced back to the repository.
-   Validate missing files, duplicate identifiers, broken internal
    lesson references, and invalid enhancement metadata during
    ingestion.
-   Do not invent curriculum content or assume that every lesson has an
    interactive enhancement.

### 4.4 Proposed enhancement approach

Use a small metadata sidecar to associate interactive components with
lesson sections. For example:

``` json
{
  "lessonId": "load-balancing",
  "enhancements": [
    {
      "anchor": "load-balancing-algorithms",
      "type": "interactive",
      "component": "LoadBalancerSimulator"
    },
    {
      "anchor": "health-checks",
      "type": "diagram",
      "component": "HealthCheckDiagram"
    }
  ]
}
```

This is an illustrative shape, not a finalized schema. The
implementation blueprint should define and validate the actual schema.

The renderer should load the Markdown, identify the relevant anchor, and
insert the registered enhancement at the appropriate location. Do not
execute arbitrary components or code from Markdown. Interactive
components must come from a controlled application-side registry.

## 5. MVP definition

### 5.1 MVP objective

Deliver one complete, coherent learning journey around **load
balancing**:

> A learner reads and understands a load-balancing lesson, explores a
> visual architecture, experiments with routing behaviour, introduces a
> backend failure, observes the resulting system behaviour and metrics,
> completes a knowledge check, and can return later without losing their
> progress.

The MVP is successful when this end-to-end journey works reliably. It is
not necessary for every existing lesson or every curriculum module to be
interactive.

### 5.2 First topic and simulator

-   **First learning topic:** Load balancing.
-   **First simulator:** Load balancer simulator.
-   **Simulation depth:** Visual and deliberately simplified.
-   **Visual identity:** Dark developer workspace.

The simulator should be meaningful and internally consistent, but it
should not attempt to reproduce a production load balancer or a complete
distributed system.

### 5.3 MVP feature scope

  -----------------------------------------------------------------------
  Feature                 MVP expectation         Priority
  ----------------------- ----------------------- -----------------------
  Application shell       Navigation, routing,    P0
                          dark theme, responsive  
                          layout                  

  Dashboard               Continue learning,      P0
                          recent activity, basic  
                          progress, quick access  
                          to playground           

  Curriculum              Browse available        P0
                          modules and lessons     

  Lesson viewer           Render existing         P0
                          Markdown faithfully     

  Lesson enhancements     Support registered      P0
                          interactive             
                          diagrams/components at  
                          lesson anchors          

  Load balancer           Configure and visualize P0
  playground              routing across backend  
                          servers                 

  Routing algorithms      Round Robin, Weighted   P0
                          Round Robin, Least      
                          Connections             

  Backend controls        Configure a small       P0
                          number of servers and   
                          their health/capacity   

  Failure experiment      Disable and recover a   P0
                          backend; demonstrate    
                          health-check behaviour  

  Simulation metrics      Calculate and display   P0
                          metrics from simulation 
                          state                   

  Guided challenges       Three initial           P1
                          load-balancing          
                          challenges              

  Knowledge check         A small quiz or         P1
                          scenario-based check    
                          associated with the     
                          lesson                  

  Progress tracking       Persist lesson          P1
                          completion and quiz     
                          results locally         

  Bookmarks and notes     Save useful concepts    P2
                          for later               

  AI tutor                Not part of MVP         Future

  Architecture Design     Not part of MVP         Future
  Studio                                          

  Multi-user/community    Not part of MVP         Future
  features                                        
  -----------------------------------------------------------------------

Priority definitions: - **P0:** Required for the first usable end-to-end
experience. - **P1:** Expected in the first polished MVP iteration after
the core flow works. - **P2:** Useful but may be deferred without
blocking the MVP.

### 5.4 Explicit non-goals

Do not add the following to the MVP unless a concrete need is discovered
and the scope is explicitly revised:

-   User registration, authentication, or account management.
-   Multi-user collaboration.
-   Public profiles, leaderboards, or social features.
-   A general-purpose AI chatbot or RAG system.
-   A general-purpose system-design canvas.
-   Production-grade network or distributed-system simulation.
-   Real network requests routed through simulated backend servers.
-   A backend service for each feature.
-   Cloud database or cross-device synchronization.
-   Every lesson being converted into an interactive lesson.
-   Elaborate analytics that do not improve learning.

## 6. UX and information architecture

### 6.1 Overall layout

Use a persistent left navigation/sidebar on desktop, with a central
workspace. Contextual panels may appear on lesson and playground pages.
On smaller screens, navigation and contextual panels should collapse
into accessible drawers or stacked sections.

The application should feel like a focused developer workspace: clear,
technical, calm, and easy to scan. Avoid a crowded dashboard.

### 6.2 Main navigation

Initial navigation:

1.  **Dashboard**
2.  **Learn**
3.  **Playground**
4.  **Revision**
5.  **Search** (can be a global action rather than a permanent page)
6.  **Settings**

Do not add AI Tutor or Design Studio navigation destinations until those
features exist.

### 6.3 Dashboard

The dashboard should prioritize useful actions:

-   Continue the last opened lesson.
-   Browse curriculum and see module/lesson completion.
-   Show recently opened lessons or playgrounds.
-   Provide a direct link to the load balancer playground.
-   Surface bookmarked or due-for-revision concepts when revision
    support exists.

Avoid vanity metrics, streak pressure, or decorative statistics in the
MVP.

### 6.4 Learn / curriculum

The curriculum experience should support:

-   Expandable modules.
-   Lesson navigation.
-   Completion indicators.
-   Basic search or filtering when feasible.
-   Module-level progress.
-   Stable lesson URLs or identifiers.

### 6.5 Lesson viewer

On desktop, use a three-region layout where practical:

-   **Left:** Module and lesson navigation.
-   **Center:** Main lesson content.
-   **Right or contextual area:** Related concepts, lesson tools, and
    interactive enhancements.

On smaller screens, make side panels collapsible.

The renderer should preserve the original lesson structure, including
objectives, prerequisites, theory, real-world examples, deep dives,
hands-on exercises, common misconceptions, summaries, key takeaways,
reflection questions, and next steps where present.

Lesson actions may include:

-   Open a related playground.
-   Bookmark the lesson or a concept.
-   Mark the lesson complete.
-   Navigate to related lessons.
-   Start a knowledge check.

### 6.6 Playground

The playground should prioritize the system visualization.

Suggested desktop arrangement:

-   **Left panel:** Traffic and load-balancer configuration.
-   **Center:** Client → load balancer → backend architecture and
    request-flow visualization.
-   **Right or lower panel:** Metrics, backend state, and event log.

Controls should be understandable and should explain their effect. Do
not overwhelm the initial experience with production-specific options.

### 6.7 Revision

The initial revision experience should be modest:

-   Questions associated with the load-balancing lesson.
-   Basic concept and scenario questions.
-   Record answers and results.
-   Allow the user to mark concepts as understood or needing review.

A full spaced-repetition algorithm can be implemented later.

## 7. Load balancer simulator specification

### 7.1 Purpose

Teach the effects of routing algorithms, unequal backend capacity,
health checks, and backend failures through an interactive visual model.

### 7.2 Initial controls

  -----------------------------------------------------------------------
  Control                             Initial scope
  ----------------------------------- -----------------------------------
  Routing algorithm                   Round Robin, Weighted Round Robin,
                                      Least Connections

  Number of servers                   Approximately 2--5

  Traffic volume                      A configurable request batch,
                                      initially around 10--200 requests

  Server capacity                     Configurable per server

  Server health                       Healthy / Unhealthy

  Health checks                       Enabled / Disabled

  Simulation actions                  Run, pause if supported, reset,
                                      disable/recover server
  -----------------------------------------------------------------------

Exact control ranges can be adjusted during implementation based on
usability and model simplicity.

### 7.3 Visual behaviour

The simulator should show:

1.  Requests entering from a client.
2.  The load balancer making routing decisions.
3.  Requests being assigned to backend servers.
4.  Backend health and load.
5.  Successful and failed requests.
6.  Relevant changes after a server is disabled or recovered.

Animate a limited number of individual requests and use aggregate
counters for larger batches. Do not animate every request at high
volumes if it makes the visualization noisy or slow.

### 7.4 Algorithms

**Round Robin** - Cycle through eligible backends in order. - Do not
silently imply that it accounts for server capacity.

**Weighted Round Robin** - Use configured weights to influence the
proportion of requests assigned to each backend. - Explain that weights
are configured routing preferences and are not automatically equivalent
to measured real-time capacity.

**Least Connections** - Assign to the eligible backend with the fewest
active connections in the simplified model. - Define deterministic
tie-breaking so results are repeatable.

### 7.5 Simplified model

The first simulator is visual, not production-accurate. A small
deterministic model is preferred.

Potential model concepts:

-   Configured backend capacity.
-   Simulated request processing duration.
-   Backend health state.
-   Load-balancer health-check knowledge.
-   Request assignment.
-   Successful and failed requests.
-   Optional simple queue or rejection behaviour if needed to explain
    overload.

Do not claim to simulate real TCP connections, network packets,
operating-system scheduling, actual cloud load balancers, or real server
processes.

A critical distinction: a backend's actual health and the load
balancer's knowledge of that health are not necessarily the same. With
health checks disabled, or before a check detects a failure, requests
may still be sent to an unavailable backend. The simulation should
represent this distinction if health-check behaviour is demonstrated.

### 7.6 Metrics

Metrics must be derived from the simulation state, not hardcoded or
independently fabricated.

Possible metrics:

-   Total requests.
-   Successful requests.
-   Failed requests.
-   Success/error rate.
-   Average simulated latency.
-   Per-backend assigned/completed requests.
-   Per-backend utilization or load indicator.
-   Number of healthy backends.

Label metrics as simulated. Define exactly how each metric is
calculated. Do not display a metric unless the simulation model actually
supports it.

### 7.7 Initial guided challenges

**Challenge 1 --- Equal distribution** - Configure Round Robin. - Run a
request batch. - Observe the assignment pattern. - Explain why requests
are distributed as they are.

**Challenge 2 --- Unequal server capacity** - Configure backends with
different capacities. - Compare Round Robin and Weighted Round Robin. -
Observe why equal request distribution may not be ideal for unequal
backends.

**Challenge 3 --- Backend failure** - Make one backend unavailable. -
Compare behaviour with health checks enabled and disabled. - Observe
request failures and redistribution. - Recover the backend and observe
how it returns to service.

Challenge instructions and expected outcomes should be based on the
actual simulator implementation.

## 8. Technical architecture

### 8.1 Architecture decision

Use a **frontend-first, modular application** for the MVP. No backend is
required initially.

The application should have clear internal boundaries so that future
features can be added without splitting it into services prematurely.

### 8.2 Recommended stack

  -----------------------------------------------------------------------
  Concern                             Initial recommendation
  ----------------------------------- -----------------------------------
  UI framework                        React

  Language                            TypeScript

  Build tooling                       Vite

  Styling                             Tailwind CSS

  Routing                             React Router

  Markdown rendering                  react-markdown + remark-gfm

  Initial diagrams                    Custom SVG and React components

  Future free-form diagrams           React Flow, when needed

  Charts                              Recharts, only where useful

  Local persistence                   IndexedDB, optionally through Dexie

  Icons                               Lucide React

  Unit/component tests                Vitest + React Testing Library

  End-to-end tests                    Playwright

  Content ingestion                   Python script or a suitable
                                      build-time TypeScript tool

  Backend                             None in MVP

  Database                            None in MVP
  -----------------------------------------------------------------------

Library versions should be selected and checked at implementation time
rather than copied blindly from this document.

### 8.3 Logical application modules

1.  **Application shell:** routing, layout, navigation, theme.
2.  **Content module:** lesson index, Markdown loading/rendering,
    enhancement metadata.
3.  **Simulation module:** load-balancer algorithms, simulation state,
    events, metrics.
4.  **Learning module:** quizzes, challenges, completion.
5.  **Persistence module:** progress, bookmarks, notes, saved
    configurations.
6.  **Presentation components:** reusable controls, diagrams, cards,
    status indicators.

### 8.4 Important separation

The load-balancer simulation engine must be independent of React.

It should accept typed configuration and simulation inputs, then produce
typed state, events, and metrics. React components should render the
state and send user actions to the engine.

This separation enables:

-   Unit testing without a browser UI.
-   Deterministic repeatable scenarios.
-   Reuse of the engine in a future interface.
-   Clear distinction between simulation logic and visualization.
-   Easier debugging of incorrect routing or metrics.

### 8.5 Browser persistence

Use browser storage for MVP user state:

-   **IndexedDB:** lesson progress, quiz attempts, bookmarks, notes, and
    saved simulator configurations.
-   **localStorage:** small preferences such as theme or
    compact-navigation state, if appropriate.

Create a small persistence abstraction rather than scattering raw
browser-storage calls across UI components.

The app should handle missing, invalid, or older saved data gracefully.
Include a simple data-versioning/migration approach for persisted
records if the schema evolves.

### 8.6 Future backend boundary

A backend may be introduced later for:

-   Cross-device synchronization.
-   User accounts.
-   AI tutor and retrieval.
-   Shared challenges or configurations.
-   Public product features.

Potential future technologies include FastAPI and PostgreSQL, with
pgvector only if semantic retrieval is required. These are future
options, not MVP commitments.

## 9. Proposed project structure

A possible initial structure:

``` text
systems-lab/
├── public/
├── content/
│   ├── lessons/
│   ├── index.json
│   └── enhancements/
├── scripts/
│   └── ingest-content/
├── src/
│   ├── app/
│   │   ├── App.tsx
│   │   ├── router.tsx
│   │   └── providers.tsx
│   ├── components/
│   │   ├── layout/
│   │   ├── navigation/
│   │   └── ui/
│   ├── features/
│   │   ├── dashboard/
│   │   ├── curriculum/
│   │   ├── lessons/
│   │   ├── playground/
│   │   │   └── load-balancer/
│   │   ├── revision/
│   │   └── progress/
│   ├── engines/
│   │   └── load-balancer/
│   │       ├── algorithms/
│   │       ├── simulation/
│   │       ├── metrics/
│   │       └── types/
│   ├── services/
│   │   ├── content/
│   │   └── storage/
│   ├── hooks/
│   ├── lib/
│   ├── styles/
│   └── types/
├── tests/
├── package.json
└── README.md
```

This is a proposed starting point, not a requirement to create every
directory immediately. Keep the structure proportional to the code that
exists.

## 10. Visual design direction

### 10.1 Agreed identity

**Dark developer workspace.**

It should feel technical, focused, modern, and comfortable for extended
reading and experimentation. It should not look like a generic corporate
admin dashboard.

### 10.2 Suggested palette

  Role               Suggested value
  ------------------ -----------------
  Main background    `#0B0F19`
  Sidebar            `#111827`
  Surface            `#171F2D`
  Elevated surface   `#202B3B`
  Primary accent     `#60A5FA`
  Success            `#34D399`
  Warning            `#FBBF24`
  Error              `#F87171`

These are starting tokens, not immutable requirements. Maintain contrast
and accessibility.

### 10.3 Design rules

-   Use dark navy/charcoal rather than pure black for every surface.
-   Use blue for primary actions and focus.
-   Use green, amber, and red consistently for system status.
-   Use monospace fonts selectively for code, commands, and technical
    metrics.
-   Maintain clear hierarchy between lesson reading and interactive
    controls.
-   Use restrained borders, shadows, and animation.
-   Make the playground visualization the visual focus.
-   Support desktop and tablet layouts; make smaller screens usable
    through responsive stacking and collapsible panels.
-   Avoid decorative animation that does not explain system behaviour.

## 11. Development milestones and dependencies

Build the product as a vertical slice, in the following order.

### M1 --- Application foundation

Tasks: - Initialize React, TypeScript, and Vite. - Set up Tailwind and
design tokens. - Implement application routing and the main layout. -
Build sidebar/navigation. - Create dashboard, curriculum, lesson, and
playground page shells.

Exit criteria: - The application starts reliably. - Navigation works. -
Dark theme is consistent. - Page layout works on desktop and tablet.

### M2 --- Content ingestion and lesson renderer

Tasks: - Inspect the actual repository structure and lesson
conventions. - Implement a content loader/index. - Render Markdown with
GitHub Flavored Markdown support. - Support headings, tables, links,
lists, code blocks, and other structures used in the lessons. - Support
enhancement metadata and a controlled component registry. - Add
validation for content paths and lesson identifiers.

Exit criteria: - At least one real existing lesson renders faithfully. -
Navigation between lessons works. - The original Markdown is not
modified. - Missing enhancements do not break lesson rendering.

### M3 --- Load-balancer simulation engine

Tasks: - Define typed configuration and state. - Implement Round
Robin. - Implement Weighted Round Robin. - Implement Least
Connections. - Model backend capacity and health. - Model health-check
detection where used. - Calculate metrics from simulation outcomes. -
Add deterministic unit tests for algorithms and scenarios.

Exit criteria: - The engine works independently of React. - Same
configuration and inputs produce repeatable results. - Routing and
metric calculations are covered by tests. - Simulation assumptions and
limitations are documented.

### M4 --- Playground interface

Tasks: - Build the client/load-balancer/backend topology using SVG or
React components. - Add traffic and routing controls. - Show request
assignments and backend state. - Add run/reset and failure/recovery
actions. - Show metrics and an event log. - Keep animation readable and
performant.

Exit criteria: - Changing controls changes the simulation. - Visualized
state corresponds to engine state. - Failure and recovery are visible. -
Metrics update from actual simulation results.

### M5 --- Learning integration

Tasks: - Associate the load-balancing lesson with its playground
enhancement. - Add links between lesson sections and relevant
experiments. - Implement the three guided challenges. - Add a small
knowledge check. - Record completion and quiz results.

Exit criteria: - A user can complete the full learn → experiment → break
→ understand → check journey. - Challenges are consistent with simulator
behaviour. - Results and completion are saved locally.

### M6 --- Persistence, testing, and polish

Tasks: - Persist progress and saved configurations in IndexedDB. -
Restore state after refresh. - Handle malformed or outdated local data
safely. - Add responsive refinements. - Test the complete user
journey. - Prepare static deployment.

Exit criteria: - Progress survives a refresh and browser restart. - The
core experience works without a backend. - No critical console errors or
broken navigation. - The MVP acceptance criteria below are satisfied.

## 12. MVP acceptance criteria

The MVP is considered complete when:

### Content and navigation

-   Existing Markdown content renders correctly without rewriting source
    files.
-   A user can browse the curriculum and open lessons.
-   Lesson navigation and stable identifiers work.
-   Interactive enhancements can be associated with lesson sections.
-   A missing enhancement does not make the lesson unusable.

### Simulator

-   All three initial routing algorithms work according to documented
    rules.
-   Users can configure backend servers and traffic.
-   Request assignment is visible.
-   Backend health can be changed and restored.
-   Health-check behaviour is represented accurately within the
    simplified model.
-   Metrics are calculated from simulation state.
-   Reset returns the simulation to a known initial state.

### Learning

-   The load-balancing lesson links to its playground.
-   The three guided challenges can be completed.
-   A knowledge check can be answered and evaluated.
-   Completion and quiz results are persisted.

### Persistence and UX

-   Progress survives refresh.
-   Saved simulator configurations can be restored.
-   Dark styling is consistent.
-   The experience is usable on desktop and tablet.
-   The complete learning journey can be completed without a backend
    account.

## 13. Future direction --- not part of the MVP

The longer-term product direction remains a balanced interactive
engineering learning platform.

Potential future pillars:

### Learn

-   Full curriculum experience across all existing lessons.
-   Richer diagrams and interactive lesson components.
-   Concept graph and prerequisite navigation.

### Playground

-   Database replication and consistency simulator.
-   Kafka partitions, consumers, offsets, and lag simulator.
-   Kubernetes scheduling and autoscaling simulator.
-   DNS resolution, caching, and TTL simulator.
-   More failure-injection scenarios.

### AI Tutor

-   Retrieval-augmented answers grounded in the curriculum.
-   Lesson-aware explanations.
-   Concept comparisons and connections.
-   Guided debugging and interview practice.
-   References to the lessons supporting an answer.

### Revision

-   Flashcards.
-   Scenario-based quizzes.
-   Spaced repetition.
-   Weak-topic tracking.
-   Daily short revision sessions.

### Design Studio

-   Visual architecture canvas.
-   Component library and connections.
-   Failure scenarios.
-   Architecture review and design challenges.

### Book Store case study

The existing evolving Book Store application can eventually become a
persistent case study that shows how a simple application grows through
APIs, databases, caching, containers, Kubernetes, messaging,
observability, CI/CD, resilience, and production architecture.

These are future opportunities. Do not let them expand the first MVP.

## 14. Engineering guardrails

These rules should guide implementation and future conversations.

1.  **Do not silently change agreed product decisions.** If a change
    appears useful, explain the trade-off and ask for approval.
2.  **Do not build future features early.** AI, authentication, Design
    Studio, and multi-user functionality are outside MVP scope.
3.  **Do not rewrite the curriculum.** The Systems From Scratch
    repository remains canonical.
4.  **Do not create duplicate sources of truth.** Generated application
    content is derived from the repository.
5.  **Do not couple simulation logic to React.**
6.  **Do not hardcode metrics.** Metrics must be derived from simulation
    state.
7.  **Do not overstate simulation realism.** Document assumptions and
    limitations in the UI or accompanying explanation.
8.  **Prefer deterministic tests and reproducible scenarios.**
9.  **Keep the application frontend-first.** Add backend infrastructure
    only when a real requirement justifies it.
10. **Build in dependency order.** Do not build the full playground
    before the application shell and content integration are understood.
11. **Preserve usability.** Interactivity must make learning clearer,
    not merely make the interface busier.
12. **Keep documentation current.** Record meaningful architectural
    decisions and changes to scope.

## 15. How future work should use this document

At the start of a new conversation or implementation phase:

1.  Read this document first.
2.  Identify the current milestone and what has actually been
    implemented.
3.  Inspect the current repository/codebase before assuming the state of
    implementation.
4.  Separate completed work, in-progress work, and proposed work.
5.  Continue from the existing implementation rather than recreating
    files or architecture.
6.  If the codebase contradicts this document, report the discrepancy
    and determine whether the code or the specification is stale.
7.  Update this document when a product decision is explicitly changed.
8.  Do not mark a milestone complete based on intention; verify its exit
    criteria.

### Decision-change protocol

When a proposed change affects audience, MVP scope, content strategy,
simulator depth, visual identity, architecture, or acceptance criteria:

-   State the current agreed decision.
-   Explain the proposed change and its reason.
-   Describe consequences for scope and existing work.
-   Obtain explicit confirmation before treating it as approved.
-   Update this document after approval.

## 16. Current project status

At the time this document was created:

-   Product vision and MVP direction have been agreed.
-   Initial audience is personal use.
-   Content strategy is to preserve existing Markdown and progressively
    enhance it.
-   First simulator is load balancing.
-   Simulator depth is visual and simplified.
-   Visual identity is dark developer workspace.
-   Frontend-first architecture with local persistence is the agreed MVP
    direction.
-   No implementation milestone is claimed as completed by this
    document.

### Next action

Before implementation, create a concrete engineering blueprint based on
this specification. It should define:

-   Actual source repository layout and content-loading approach.
-   Initial route and page/component hierarchy.
-   Markdown rendering and enhancement metadata contract.
-   TypeScript types for the simulator.
-   Deterministic simulation rules and metric definitions.
-   Persistence data model.
-   Milestone-level implementation tasks and tests.

Do not begin by implementing every feature. Start with M1 and proceed in
dependency order.

------------------------------------------------------------------------

**End of specification.**

This document records the agreed direction as of 26 December 2026. It is
a project context and decision record, not proof that any implementation
has already been completed.
