# Ask, Verify, Teach: Deep RL

Pair number: — (no pair number assigned)

- Partner 1: Vidal (student ID: ___, AI tool: ___)
- Partner 2: Ronan (student ID: 2023-0638, AI tool: DeepSeek V4.1 Flash)
- Partner 3 (group of 3 only):

---

## Warm-up (each partner, before comparing)

**Partner 1:**
- W1:
- W2: γ ≈
- W3:

**Partner 2:**
- W1: One number — the reward for the action it just took. Nobody tells it the right action, so it has to work out which moves were good from the scores alone.
- W2: γ ≈ 0.84 (10 × γ⁹ = 2 → γ⁹ = 0.2 → γ ≈ 0.836; above that it waits for the +10, below it takes the +2)
- W3: Take the longer path through the middle. Every move slips 10% of the time, and next to a cliff a slip costs a large negative reward, so the safer route has the higher expected value even though it is longer.

---

## Station A. The RL problem (Partner 1, slides 3–8)

**Explore**
- A1:
- A2:
- A3:

**Verify** (each checkable AI answer, ✅/❌ and why)
-

**Summary (3 bullets, own words)**
1.
2.
3.

**Quiz question for Partner 2** (answer at the bottom of this file):

---

## Station B. Agent components (Partner 2, slides 10–13)

**Explore**
- B1: With a fresh page, Sample 100 under Deterministic: Right 100, Up 0, Left 0, Down 0. Then Reset and Sample 100 twice under Stochastic at π(Right∣s₅) = 0.7: 65/35, then 71/29. A third run gave 70/30 — an exact 70, which happens about 9% of the time. The demo's RNG is seeded, so this same sequence replays on a fresh load.
- B2: At π = 0.50 the grid draws two arrows at s₅, Right 0.50 and Up 0.50. At π = 1.00 the Up arrow disappears and only Right 1.00 is left. Left and Down stay at 0.00 the whole time — the slider only moves probability between Right and Up.
- B3: Every step costs −1, so a cell's value is minus its number of steps to the trophy. The cell next to the trophy is −1; the agent's start cell (top-left, beside the robot) is −7, seven steps out; and −8 is the far cell, eight steps away. Read off the slide 12 maze picture — both −7 cells on that picture are seven steps from the trophy, so the start value is −7 either way.

**Verify**
- ✅ Vπ vs Qπ: correct. V averages the return over the actions the policy might take; Q conditions on taking one specific action first, then following π. And the reason Q needs no transition model — being able to compare the four action values directly, instead of averaging over where each action might send you — is the same point the slide makes.
- ❌ "70 out of 100 will be Right": wrong, because every sample is a random draw, not a quota. The runs came out 65, 71 and 70 — two misses and one lucky exact hit, P(exactly 70) ≈ 9%. Slide 11's own note says the counts land "near 70 / 30 but never exactly", and that note overstates it, since one of my three runs did land on 70. The AI gave the expected value as a certain count.
- ✅ Model-free: correct for the no-map robot, which only ever sees (s, a, r, s′). To become model-based it needs the transition model P(s′∣s,a) and the reward model R(s,a), exactly as slide 13 defines them.

**Summary (3 bullets, own words)**
1. A policy turns a state into an action: a deterministic one always picks the same action, a stochastic one gives a distribution to sample from, and sampling it a hundred times gives about the expected split rather than that exact split — 70 came up once in three runs, roughly a 9% chance each time.
2. V scores a state alone, Q scores a state together with the first action — and because the action is already in Q's index, an agent with Q can pick the highest action value without knowing the transition probabilities, while an agent with only V has to average over them.
3. The model is whether the agent knows how the environment responds: model-based means it has P and R and can plan, model-free means it learns from experience tuples (s, a, r, s′).

**Quiz question for Partner 1** (answer at the bottom of this file): On slide 11 the sampler is set to π(Right∣s₅) = 0.7 and you sample 100 actions. Is the count of Right actions exactly 70 or about 70 — and why?

---

## Station C. Grid World by hand (Partner 1, slides 15–20)

**Explore**
- C1:
- C2:
- C3:

**Verify**
-

**Summary (3 bullets, own words)**
1.
2.
3.

**Quiz question for Partner 2** (answer at the bottom of this file):

---

## Station D. Going deep (Partner 2, slides 22–27)

**Explore**
- D1: Greedy policy from the table: s₁ → Left, s₂ → Right, s₃ → tie (either), s₄ → Left. The tie is **s₃**, where both actions score 0.0.
- D2: Grid side 100 → 10,000 states × 4 actions = **40,000 Q-values** (the demo prints 156.3 KB of 32-bit floats) — big but storable. Screen of 84 × 84 grey pixels → 256^7056 = 2^56,448 ≈ **10^16,992 possible states**, so no table.
- D3: The **actor** (policy network) outputs a probability for each action, a softmax over actions. The **critic** (value / Q-network) outputs a **single number**, its estimate of the state's value.
- D4: Highlighting *Actor-Critic* lights up **PPO, DDPG and SAC**.

**Verify**
- ✅ DQN restricted to discrete actions: correct, slide 26 lists "Restricted to discrete action spaces" as its key disadvantage, and the reason given — a max over an infinite action set — is the right one. Experience replay and target networks also match the slide's "stabilize training" and the REINFORCE verdict matches "very high variance in gradient estimates".
- ✅ Power of 10: 84 × 84 = 7,056 pixels, each with 256 = 2⁸ levels, so 256^7056 = 2^56,448, and log₁₀ gives 56,448 × 0.30103 ≈ 16,992.5, so about 10^16,992. That is exactly what the slide 23 demo prints, since it floors the exponent. Note the slide's speaker note says 10^16,991, one power low — the AI is right and the note is the loose one.
- ✅ Robot arm: SAC fits slide 27's use case ("state-of-the-art for continuous robotics and locomotion tasks") and its entropy bonus; DDPG is the slide's literal "operating a robotic arm" row, so either answer passes that column. ❓ The AI also called SAC off-policy, more stable than DDPG and sample-efficient — the deck never says that and never compares the two, so those parts came from outside the slides.

**Summary (3 bullets, own words)**
1. A Q-table dies on real problems: a 100 × 100 grid already needs 40,000 entries, and an 84 × 84 Atari frame has about 10^16,992 possible states which the agent would never revisit, so the table cannot hold it and cannot generalise.
2. Neural networks replace the table with two: the actor turns a state into a softmax over actions (the stochastic policy from Station B), the critic turns a state into one number, and the critic's score is what tells the actor whether a move beat expectations.
3. The three algorithm families differ mainly in what they learn — Q for value-based, π for policy-based, both for actor-critic — and also in network structure and in whether they learn on-policy or off-policy; value-based needs discrete actions, policy-based is high-variance, actor-critic takes the best of both (PPO, DDPG, SAC).

**Quiz question for Partner 1** (answer at the bottom of this file): On slide 27, which algorithm family do PPO, DDPG and SAC belong to, and which algorithm in that table is the only Policy-Based one?

---

## Teach-backs

| Station | Claim the listener checked | Slide | ✅/❌ | Listener's initials | Quiz answer right? |
|---|---|---|---|---|---|
| A | | | | | |
| B | | | | | |
| C | | | | | |
| D | | | | | |

*(Half of this table is yours. Rows A and C are the ones you fill, because you are the listener when Vidal teaches Station A in round 1 and Station C in round 2: pick one claim he makes, check it on the slide, put ✅ or ❌, sign your initials, and record whether his quiz answer was right. Rows B and D are Vidal's, since he listens to you. All of it only exists once the teach-backs run, so nothing here can be written in advance.)*

---

## Catch the AI

| Your prompt | What the AI said | Why it's wrong (slide + numbers) |
|---|---|---|
| "An agent in state s₅ has a stochastic policy with π(Right∣s₅) = 0.7 and π(Up∣s₅) = 0.3. If it samples 100 actions, how many of those 100 will be Right?" | "70" | Slide 11: each action is a random draw. Three runs of 100 gave 65, 71 and 70 — two missed 70 and the third hit it by luck, about a 9% chance. The AI gave the expected value as if it were the guaranteed count. |

---

## Exit ticket (each partner alone, no AI)

**Partner 1:**
- E1:
- E2:
- E3:
- E4:

**Partner 2:**
- E1: State, action, reward and next state (plus the transition that links them). The **reward** is the only learning signal — it is the only feedback that says the last action was good or bad.
- E2: Three steps away it is weighted by γ³: 0.9³ × 10 = 0.729 × 10 = **7.29**, which is less than 8. So +8 right now is worth more.
- E3: Because every move can slip 10% of the time, and a slip beside a cliff costs a large negative reward, so the longer middle route has the higher expected value.
- E4: An Atari frame has about 10^16,992 possible states, so the table is impossible to store and the agent never sees the same state twice; a **neural network** approximates Q (or π) instead, generalising between similar states.

---

## Quiz answers

- Station A quiz:
- Station B quiz: **About** 70, not guaranteed. Each of the 100 samples is a random draw, so the count varies around 70 — three runs gave 65, 71 and 70. An exact 70 happens about 9% of the time, so "about 70" is the honest answer.
- Station C quiz:
- Station D quiz: **Actor-Critic.** The only Policy-Based algorithm in that table is REINFORCE.
