# Edutainment explorations README

Prototypes and specs for projects that both promote education, but in an entertaining way.

## Specifics:

1. Teaching computer science and related thinking
2. Providing learners with a safe and encouraging environment, promoting exploration and agency
3. Providing groups of learners a shared space


## Imagination time

Imagine a console. It could be a terminal, or it could be a game interface, but a console that a learner controls. A learner can create files, execute them, work with them. Is it Linux? Is it something else? It doesn't matter. The point is that it is their space, and it's powerful, and self-contained.

Now it's not powerful from the start, a learner needs to discover the power, step by step. There are tutorials, mini challenges, and quests. There are underlying learning trees and a way to write these lessons, authored by each educator building their own content, but for the learner, it's just an experience.

## Key goals

Ideal for students, teachers, and life-long learning groups. Age range is up to the educator; the only hard requirement is that a learner can read and type.

1. Teaching/learning
  - Gives learners agency, forcing them to discover and play
  - Provide lessons, and challenges
  - Focus on continual proof versus testing (continuous assessment, a standard education concept, rather than discrete exams)
2. Safety
  - high level of learner safety with severely limited PII
    - Learners only need a username and password
    - Teachers need an email address
3. Affordability
  - Flexible licensing and hosting (similar to Obsidian, pico-8)
    - Paid: hosted (shared), or hosted (private, AKA enterprise)
    - Free: self-hosted
4. Packaging and delivery
   - Does not have dependencies, other than the basics (computer, Linux, Windows, MacOS)
     - can be run in a browser (like pico-8)
     - can be run locally

## Proving the concepts

This repo contains POCs, not actual product code. The purpose of the concepts is to test out parts of the system, to determine both functional and system approaches.

Build order, most to least critical:

1. Learning and exploration system. Student environment, a sandboxed, safe environment. This is the one true unknown in the project (see Open questions), so it needs to be proven alone, with a single hand-built lesson, before anything else is built on top of it.
2. Authoring system (based on ~/projects/thwarter). Teachers and experts can author flexible learning paths. Depends on the learning and exploration system having a stable content format to author against.
3. Teacher system. Teachers can follow student progress, help them along, and make other adjustments. Depends on the learning and exploration system producing real learner activity to track.
4. School system. Visibility into a wider set of groups. A rollup over the teacher and learning systems; low technical risk, but only meaningful once they have real data.
5. Management system. Visibility into the entire hosted system, for operational needs. Independent of the other four and doesn't validate the product concept, so it can run in parallel with them or be deferred past the POC phase.

## Open questions

- **Console fidelity**: is the console a real POSIX/Linux shell, or a themed interface that behaves like one? TBD.
