**Senior PM, AI & Data Science at impact.com, London.** I build robot learning systems, fine-tune models and design agent harnesses.

## Robotics

- **[RoboSift](https://github.com/emilija-tashevska/RoboSift)**: built a tool that finds the robot demonstrations worth training on. A local Qwen3-VL model scores every episode on task completion, visibility, use of time and recording quality, and the best ones export as a LeRobot dataset straight to Hugging Face. Tested on DROID-100.
- **[Reality Check](https://github.com/emilija-tashevska/rc-sim-demos/tree/dt/main)**: led integration, testing and submissions for our team at AI Engine's robotics hackathon, driving a UR12e arm in MuJoCo from three cameras and a text instruction. We pivoted from fine-tuned SmolVLA (best score 6.9) to a scripted policy with perception, inverse kinematics, a planner and assembly skills, and pushed our score to 54 in one weekend.
- **SO-101**: built my own leader-follower arm, recorded demonstrations and trained ACT and SmolVLA policies on GPUs. Now teaching it to pick fruit.
- **Hardware**: top 5 at the Axiometa x Anthropic Hardware Hack with a rotary encoder on a knitting machine that tells you when to change thread colour.

## Fine-tuning and research

- **[kalshi-macro-forecaster](https://github.com/emilija-tashevska/kalshi-macro-forecaster)**: designed and built an end-to-end stack for fine-tuning an LLM to forecast Fed decisions as calibrated probabilities: a point-in-time data layer (FRED, SPF, Fed text, Kalshi, Polymarket), leakage-safe retrieval over 28k chunks of Fed text, 1,022 SFT examples and a LoRA pipeline for Llama 3.1 8B. Every model is judged on Brier score, log loss and calibration against XGBoost, a vanilla LLM and the base rate.
- **[black-swan-event-intelligence](https://github.com/emilija-tashevska/black-swan-event-intelligence)**: scored 16,750 settled Kalshi markets to test whether prediction markets are wrong in a consistent way. Found that most of the apparent bias comes from where trades happen, not what traders believe, after catching a stale-price issue in 7,320 markets that had overstated the headline. [Live dashboard](https://emilija-tashevska.github.io/black-swan-event-intelligence/)

## Agent harnesses

- **Reality Check agent team**: ran Claude agents, Devin and Codex in parallel through the night, each on its own branch and reporting results in its PR, and gated every merge on a full test run with the robot's safety stops on.
- **[RoboSift review agent](https://github.com/emilija-tashevska/RoboSift/tree/main/.github/pr-review)**: designed an agent that reviews and merges RoboSift's pull requests with no human checking after it: written rules, fixed verdicts, re-reviews that confirm earlier problems were fixed, and a setup where no pull request can change its own reviewer.
- **[funding-radar](https://github.com/emilija-tashevska/funding-radar)**: built a daily pipeline that tracks newly funded UK and European startups across news feeds, GDELT, 15 VC sites and Companies House. Cheap filters run before any model call, Claude Sonnet extracts, Claude Opus scores, and a hand-labelled accuracy set catches regressions.

## Background

M&A at JPMorgan and Bank of America, BCG, private equity at TowerBrook. Economics at UCLA, MSc at HEC Paris.
