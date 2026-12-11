# AI logs

Marks: ✅ verified, ❌ wrong, ❓ couldn't check.

## Partner 1: Vidal (tool: …)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| 1 | A | | | |

## Partner 2: Ronan (tool: DeepSeek V4.1 Flash)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| 1 | B | Slide 12 text pasted; explain Vπ(s) vs Qπ(s,a) on a 3×3 grid, and why Q can act without transition probabilities | V averages the return over the policy's actions; Q conditions on the first action. With Q you read argmax over actions directly; with V you need Σ P(s′∣s,a)[R + γV(s′)] to rank them. | ✅ |
| 2 | B | π(Right∣s₅) = 0.7 and π(Up∣s₅) = 0.3, sample 100 actions — how many will be Right? | "70". | ❌ each sample is a random draw: runs gave 65, 71 and 70, so 100 samples land around 70 and are not guaranteed to be 70 — the expectation is not the count (an exact 70 is about a 9% chance) |
| 3 | B | No map, no P, no R, robot just tries moves — model-based or model-free, and what would make it model-based? | Model-free: it only sees (s, a, r, s′). To become model-based it needs the transition model P(s′∣s,a) and the reward model R(s,a). | ✅ |
| 4 | D | Why DQN is restricted to discrete actions, what experience replay and target networks do, and why REINFORCE has high variance | Discrete: the action is chosen by a max over a finite list. Replay reuses stored samples; the frozen target network keeps the bootstrap target stable. REINFORCE multiplies whole-episode noisy returns into the gradient. | ✅ (❓ the "decorrelates" mechanism the AI gave is not on the deck, which only says replay "reuses data well") |
| 5 | D | How many 84×84 grayscale images exist if each pixel has 256 levels? Power of 10, with working. | 84 × 84 = 7,056 pixels, so 256^7056 = 2^56,448; log₁₀ = 56,448 × 0.30103 ≈ 16,992.5, so ≈ 10^16,992. | ✅ matches the slide 23 demo, which floors the exponent; the slide's speaker note (10^16,991) is one power low |
| 6 | D | Which algorithm for a robot arm reaching for a cup, and why? | SAC: continuous actions, entropy bonus for exploration, stable continuous control; PPO if a fast parallel simulator is available. | ✅ SAC fits slide 27's "continuous robotics" row and DDPG is its literal "robotic arm" row; ❓ "off-policy", "sample-efficient" and "more stable than DDPG" are not on the deck |
