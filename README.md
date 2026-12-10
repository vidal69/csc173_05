# CSC173 Activity 05: Ask, Verify, Teach (Deep RL)

**Who:** Vidal (Partner 1) and Ronan (Partner 2)
**When:** In class, 60 minutes
**Deck (our source of truth):** [Deep Reinforcement Learning slides](https://jjmmontemayor.github.io/csc173-1s-2026/lecture/CSC173-Deep-Reinforcement-Learning)

## What is this activity, in plain words?

We learn Deep Reinforcement Learning from the slides, with an AI chatbot as our tutor.

- **The slides are always right.** The AI can be wrong, especially with numbers.
- **The AI is the helper.** We ask it questions, then **check every answer against the slides** (or a calculator).
- **We teach each other.** Each of us becomes the expert on two stations (parts of the slides), then explains them to the other. Nobody checks their own work.

Each of us uses **our own** chat with the AI (ChatGPT, Gemini, Claude, etc.).

## Words you will see (plain meanings)

| Word | Plain meaning |
|---|---|
| RL (Reinforcement Learning) | Learning by trying things and getting rewards or penalties, like training a dog with treats |
| Agent | The learner (the robot) |
| Environment | The world the agent lives in (the maze) |
| State | Where the agent is right now |
| Action | What the agent does (move up, down, left, right) |
| Reward | The score the agent gets after an action |
| Return | The total reward the agent collects over time |
| γ (gamma, "discount factor") | How much the agent cares about future rewards. Near 1 = patient. Near 0 = wants the reward now |
| Policy | The agent's rulebook: "in this state, do this action" |
| V (value) | How good it is to be in a state |
| Q | How good it is to take a certain action in a state |
| Slip | A move that goes in the wrong direction by chance (10% in our Grid World) |
| Bellman equation | The formula that works out a state's value from the values of the states next to it |
| Q-table | A big lookup table of Q values. It gets too huge for games with pictures |
| Neural network | A model that replaces the table so it can handle huge problems |
| Actor / Critic | Two networks: the actor picks actions, the critic scores how good things are |
| DQN, REINFORCE, PPO, DDPG, SAC | Names of deep RL algorithms (see slides 26 and 27) |

## The four stations

| Station | Slides | Topic | Round 1 | Round 2 |
|---|---|---|---|---|
| **A. The RL problem** | 3 to 8 | Agent, environment, reward, discount factor γ | **Vidal** | |
| **B. Agent components** | 10 to 13 | Policies, V and Q, model-based vs model-free | **Ronan** | |
| **C. Grid World by hand** | 15 to 20 | Slip, Bellman equation, best policy | | **Vidal** |
| **D. Going deep** | 22 to 27 | Q-tables breaking, neural networks, algorithms | | **Ronan** |

## The 60 minutes

| Time | What we do |
|---|---|
| 0:00 to 0:04 | **Warm-up, no AI.** Answer 3 questions alone, then compare |
| 0:04 to 0:20 | **Round 1.** Vidal does Station A, Ronan does Station B (each with their own AI chat) |
| 0:20 to 0:27 | **Teach-back 1.** Each teaches their station in 3 minutes. The listener checks one claim on the slides and answers a quiz question |
| 0:27 to 0:43 | **Round 2.** Vidal does Station C, Ronan does Station D |
| 0:43 to 0:50 | **Teach-back 2.** Same as teach-back 1 |
| 0:50 to 0:56 | **Catch the AI, together.** Find a question that makes the AI give a wrong answer, and prove it |
| 0:56 to 1:00 | **Exit ticket, alone, no AI.** Each answers 4 questions on their own |

## Every station has the same 5 steps

1. **Explore (no AI):** play with the demos on the slides and write down the numbers.
2. **Ask:** use the 2 given prompts, plus 1 prompt of your own.
3. **Verify:** check each AI answer on the slides or with a calculator. Mark it in the AI log: ✅ correct, ❌ wrong, ❓ could not check.
4. **Summarize:** write the big idea in 3 bullets, in your own words.
5. **Quiz:** write 1 question for your partner that they can check on a slide.

## Rules

- Warm-up and exit ticket: **no AI**.
- During a round, **work on your own station only**. Don't help your partner. That is what the teach-back is for.
- Don't put personal information into the AI.
- This repo is public. No grades, passwords, API keys, or screenshots showing personal info.

## Who does what

- **Vidal:** read [VIDAL-TASKS.md](VIDAL-TASKS.md)
- **Ronan:** read [RONAN-TASKS.md](RONAN-TASKS.md)

## Files we fill in

```text
activities/05/
├── answers.md   # all answers: warm-up, stations, teach-backs, Catch the AI, exit ticket
└── ai-log.md    # both partners' AI logs (prompt, short answer, ✅ / ❌ / ❓)
```

The names are already at the top of `answers.md`. Fill in your own AI tool name and student ID.

## How to submit (end of class)

1. Finish `answers.md` and `ai-log.md` **together**, so both copies are identical. If the two copies don't match, **both** of us lose points on the parts that differ.
2. **Each of us** commits and pushes `activities/05/` to **our own** CSC173 repository.
3. Each of us copies **our own** commit hash: `git log -1 --format=%H`
4. On Moodle, **each of us** submits our own repository URL and our own commit hash.

Pushing again after class does not change the submission.

## Grading (20 points, one grade for the pair)

| Part | Points |
|---|---|
| Warm-up | 1 |
| 4 stations (explore numbers match the demos + every checkable AI answer marked ✅/❌ with a reason) | 8 |
| Teach-backs (1 per station) | 4 |
| Catch the AI | 3 |
| AI logs | 2 |
| Exit ticket | 2 |

AI text with no ✅/❌ marks loses the points for that station.
