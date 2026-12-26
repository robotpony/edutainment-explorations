# Edutainment explorations README

Prototypes and specs for projects that both promote education, but in an entertaining way. This isn't directly a diegetic terminal game, but it may share a lot with the genre.

## Specifics:

1. Teaching computer science and related thinking
2. Providing learners with a safe and encouraging environment, promoting exploration and agency
3. Giving educators, whether individual or grouped into a school, a right-sized and private tenancy for their learners


## Imagination time

Imagine a console. It could be a terminal, or it could be a game interface, but a console that a learner controls. A learner can create files, execute them, work with them. Is it Linux? Is it something else? It doesn't matter. The point is that it is their space, and it's powerful, and self-contained.

Now it's not powerful from the start, a learner needs to discover the power, step by step. There are tutorials, mini challenges, and quests. There are underlying learning trees and a way to write these lessons, authored by each educator building their own content, but for the learner, it's just an experience.

The experience itself starts somewhere familiar. Perhaps in a windowing system that looks like an old Windows OS. The desktop is bare, except for a terminal and notepad, with an obscure note. Learners can explore. They read the note, they open the terminal. Some will put it together and try something. That person is rewarded.

The terminal reveals a logical linux-like experience, curated, simple, consistent, with enough similarities to the real thing that intuition and experience help.

That initial interface may not be the same for all installations, but it's a good default to imagine.

## Key goals

Ideal for students, teachers, and life-long learning groups. Age range is up to the educator; the only hard requirement is that a learner can read and type.

1. **Teaching/learning**
  - Gives learners agency, forcing them to discover and play
  - Provide lessons, and challenges
  - Focus on continual proof versus testing (continuous assessment, a standard education concept, rather than discrete exams)
2. **Safety**
  - high level of learner safety with severely limited PII
    - Learners only need a username and password
    - Teachers need an email address
3. **Affordability**
  - Flexible licensing and hosting (similar to Obsidian, pico-8)
    - Paid: hosted, shared tenancy for individual educators, classrooms stay private within it, or hosted, dedicated tenancy for a group of educators (AKA enterprise)
    - Free: download and install yourself, without support
4. **Packaging and delivery**
   - Does not have dependencies, other than the basics (computer, Linux, Windows, MacOS)
     - can be run in a browser (like pico-8)
     - can be run locally

## Tenancy

The licensing model in Key goals maps to three tenancy shapes:

- **Individual educator**: paid, hosted, shares a tenancy with other individual educators. Classrooms stay private within it.
- **Group of educators**: paid, hosted, gets a dedicated tenancy (school, district, or similar).
- **Self-hosted**: free, download and run your own instance, without support. This is its own tenancy by definition, since nothing is shared.

Worth exploring as part of the Management system POC (see below): tenancy is an operational and admin concern first, provisioning, billing, and who has visibility into what, so it's a natural fit there rather than something to validate through the learner-facing systems.

## Proving the concepts

This repo contains POCs, not actual product code. The purpose of the concepts is to test out parts of the system, to determine both functional and system approaches.

Build order, most to least critical:

1. [Learning and exploration system](learning-system/). Student environment, a sandboxed, safe environment. This is the one true unknown in the project (see Open questions), so it needs to be proven alone, with a single hand-built lesson, before anything else is built on top of it.
2. [Packaging and delivery](packaging-and-delivery/). Proves the console can run with no dependencies, in a browser (like pico-8) and locally. Depends on the learning and exploration system existing in some form to package; validates the one Key goal that otherwise had no POC behind it.
3. [Authoring system](authoring-system/) (based on ~/projects/thwarter). Teachers and experts can author flexible learning paths. Depends on the learning and exploration system having a stable content format to author against.
4. [Teacher system](teacher-system/). Teachers can follow student progress, help them along, and make other adjustments. Depends on the learning and exploration system producing real learner activity to track.
5. [School system](school-system/). Visibility into a wider set of groups. A rollup over the teacher and learning systems; low technical risk, but only meaningful once they have real data.
6. [Management system](management-system/). Visibility into the entire hosted system, for operational needs, including tenancy (see Tenancy). Independent of the other four and doesn't validate the product concept, so it can run in parallel with them or be deferred past the POC phase.
7. [Sharing and embedding](sharing-and-embedding/). Lets an educator's authored content be discovered, reused, or embedded by other educators, mirroring how pico-8 carts get shared on its BBS. Depends on the authoring system's content format being stable enough to export and reimport. Lowest priority: not required to validate the core teaching and safety concepts.

## Open questions

- **Reward system**: what actually happens when a learner is rewarded for exploring (Imagination time)? A badge or point system, a narrative or capability unlock, or something else? And how does it relate to the continuous-proof philosophy (Key goals), is the reward part of the proof trail, or a separate layer on top?
  - Decided 2026-12-25: a new capability in the console, recorded in the proof trail, so the reward is the evidence rather than a separate layer.
- **Real or simulated shell**: still undecided which one gets built. It may not need to be decided for the learner though, whether the console is a real (if curated) shell or a faithful simulation could be left as something advanced learners investigate and prove for themselves, rather than a disclosed fact. The underlying engineering choice still has to be made either way; this only changes whether the answer is exposed in the product.
  - Decided 2026-12-25: simulated, since it has to run in a browser with no dependencies and be safe for students. The first lesson keeps to a small set of commands.
