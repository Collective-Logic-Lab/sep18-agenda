# Agenda: CLL Computational Science Seminar

*September 18, 2026*

This agenda is a work in progress.

## Goals

- Promote comfort with git use and hygiene
- Discuss and form consensus around scientific computing practices for the lab, including starting a thread for continuous improvement of those practices.
- Discuss coding agents and guardrails for use; agree on initial practices
- Hold demonstration of Sol supercomputer cluster use
- Produce updated [honey-bee-behavior](https://github.com/Collective-Logic-Lab/honey-bee-behavior) repo with clear path for development, integration into scientific questions, and paper-supporting releases.
- Promote sharing of ideas around computing tools, languages, idiom, etc.
- Ancillary technical tools: `uv`, `hf`, IDEs, etc? (Suggestions welcome)
- Arrive at agreement on basic CLL standards for computational science

## Advance Prep

Here are some things you can do to prep for the meeting.

- Participants: Please sign up for and have ready a github identity to use. **Let us know your Github username!**
- Participants: Bring your own Python runtime and we'll work with what you have. If you do not have any way to run Python, please consider downloading (Google's Antigravity IDE)[https://antigravity.google/product/antigravity-ide/] ahead of the meeting. (*Note that this is not the same as the Antigravity CLI.*)
- Repo links and downloads ahead of time (to save time)
- Prof Daniels/Peter D.: Add all participants to repos/org
- Peter D.: Prep target repositories.

Finally: yes, there will be Python coding here. However, you should be able to work alongside no matter what your skill level, and all of the technologies we touch should have some use even to non-coders minimally interested in computational science.

## Agenda

### 0-1 Hours

- **Your questions.** Collection of group questions or concern
- Walk through a demo repo introducing `git` and `gh` concepts.
  - This will be a "type-along" program; not a lecture.
- Basic git workflow: cloning, branching, committing, pull requests, merge, .gitignore. And, Issues!
- Tags and releases
- Scientific questions and project layout.
- Discussion of "Coding Agents in Science" context and AGENTS.md. Disclosure norms.
- Optional: quick `uv` discussion.
- **Update questions.**

### 1-2.5 Hours

> For this exercise we will focus on updating `honey-bee-behavior`

- Environment check: This is your chance to have lots of "stupid questions" about setting up your coding environment.
  - *Your questions are not stupid, and we all know how you feel.*
- Team exercise: "minimum" files like README.md,
- Update notebooks vs. modules vs. other project layout
- Deps: requirements.txt vs. pyproject.toml
- Everyone should "land a commit." We will use pull requests and merges, and follow repository rules regarding branching.
- Agent use: Peter D. might have the most access due to expense, but we will play this by ear:
  - Write, together, AGENTS.md file(s) and commit to the repo
  - Explore using coding agents like Claude Code and Codex.
- Optional: Git mess-up exercises on a dummy repo.
- Optional Javascript/Typescript rep in the exercise, just to see multi-lingual work.
- Open a CONTRIBUTING.md document and commit/promote to latest.
- Document answers to questions where needed.
  - This should help produce CLL coding standards v0.1.0

### 2.5-3 Hours

- Using the `hive_video` repo, explore the use of HuggingFace and `hf` (for data storage)
- Demo Slurm (`sbatch`) operations/automation of bee video processing on the [Sol cluster](https://docs.rc.asu.edu/supercomputer-hardware)
- Discuss intermediate and final-state data disposition: tricky questions

## Open Items

- Is everyone comfortable with Markdown? Including Latex in Markdown?
- Notebooks in repo or not — this is the one most likely to need a real vote
- Who reviews whom, and what "enough review" means
- Whether tests are expected or aspirational