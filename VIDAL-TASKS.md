# Vidal's tasks (Partner 1)

You own **Station A** (round 1) and **Station C** (round 2). Use your own AI chat and keep your own AI log (Partner 1 table in `ai-log.md`).

Deck: https://jjmmontemayor.github.io/csc173-1s-2026/lecture/CSC173-Deep-Reinforcement-Learning

## Warm-up (0:00 to 0:04) — no AI

Answer alone, then compare with Ronan. Write yours under "Partner 1" in `answers.md`.

- W1: In supervised learning someone gives you the right answer. What does an RL agent get instead?
- W2: The agent can get +2 now or +10 nine steps later. At what γ does it stop waiting for the +10? Guess: γ ≈ ___
- W3: In a 3×3 grid where every move has a 10% chance to slip, would you walk next to a cliff or take a longer path through the middle? Why?

## Round 1: Station A, The RL problem (slides 3 to 8), 16 min

**1. Explore (no AI)**
- **A1.** Slide 5: press *Keep learning* (speed *fast*). Write down: the episode where the robot **first** reached the trophy; after how many episodes it reached the trophy **10 times out of the last 10**; how many steps its final route takes.
- **A2.** Slide 6: click through the whole loop until the episode ends. Copy the trajectory (S₀, A₀, R₁, S₁, …) and the total reward.
- **A3.** Slide 8: find the γ where the agent switches from *Feast later* to *Snack now*. Write down G(snack) and G(feast) at γ = 0.8 and γ = 0.9.

**2. Ask (copy, paste slide text where it says so)**

> I am a computer science student. Here is a slide from my lecture: "[paste slide 7 text]". Explain the Markov property with one example where it holds and one where it does not. Then explain the discount factor γ using one everyday analogy. Keep it under 200 words.

> On my slide 6 the rewards in one episode were R₁ = 0, R₂ = +1, R₃ = +5, R₄ = 0, R₅ = +10. Compute the return G₀ with γ = 0.9 using Gₜ = Rₜ₊₁ + γRₜ₊₂ + γ²Rₜ₊₃ + ⋯. Show every term.

Your own prompt (idea): ask why the reward for action Aₜ is written **Rₜ₊₁** and not Rₜ.

**3. Verify**
- Check the G₀ answer **term by term with a calculator**.
- Check the γ analogy against slide 8.
- Is the slide 5 robot's behavior consistent with what the AI said about trial and error?
- Mark each answer ✅ / ❌ / ❓ in `ai-log.md` and write why in `answers.md`.

**4. Summarize:** 3 bullets in your own words.
**5. Quiz:** 1 question for Ronan that he can check on a slide. Put the answer at the bottom of `answers.md`.

## Teach-back 1 (0:20 to 0:27)

- **You teach (3 min):** explain Station A using your 3 bullets and **at least one demo** from the slides. Don't read from the AI.
- **You listen to Ronan's Station B:** pick **one** claim he makes, check it on the slides, write ✅ or ❌ with your initials. Then answer his quiz question **without AI**.

## Round 2: Station C, Grid World by hand (slides 15 to 20), 16 min

**Tell the AI the slip rule, or it will guess:** the agent moves as intended 90% of the time, and the other 10% is **shared equally among the other neighbouring squares**. Bumping into the edge gives −1 and the agent stays.

**1. Explore (no AI)**
- **C1.** Slide 16: put the agent on **s₈** and try **Right** 100 times. How many went as intended? Then put it on **s₃** and try **Right** 100 times. What is the average reward, and why is it negative?
- **C2.** Slide 18: step to the end. Write down the four action values for s₈ (Right, Up, Left, Down).
- **C3.** Slide 19: *Run to convergence* with γ = 0.9, slip 10%. Write down V(s₁), V(s₅), V(s₈). Then tick **s₆ is a cliff**, run again, and write down V(s₃) and the arrow in s₃.

**2. Ask**

> Grid World: 3×3 grid, states s₁ to s₉ in rows (s₁ s₂ s₃ / s₄ s₅ s₆ / s₇ s₈ s₉). s₉ is the goal: entering it gives +10 and the episode ends. Moving off the grid gives −1 and the agent stays. Other moves give 0. Each action goes as intended with probability 0.9; the other 0.1 is shared equally among the other neighbouring squares. γ = 0.9, and all V values are currently 0. Compute Q(s₈, a) for a = Right, Up, Left and Down. Show every term.

> In the same Grid World, s₆ becomes a cliff: entering it gives −10 and the episode ends. Explain why the best action in s₃ changes from Down to Left.

Your own prompt (idea): ask why slide 18 says "V(s9) = 10" but uses 0.0 for s₉'s future value.

**3. Verify**
- Compare all four Q values with your C2 numbers.
- Compare the cliff explanation with what you saw in C3.
- On slide 19 with the cliff on, click s₃ and look at Q(s₃, Down). Is it what the AI predicted?

**4. Summarize:** 3 bullets. **5. Quiz:** 1 question for Ronan, answer at the bottom of `answers.md`.

## Teach-back 2 (0:43 to 0:50)

Same as teach-back 1: teach Station C, then check **one** claim from Ronan's Station D and answer his quiz question without AI.

## Catch the AI, together with Ronan (0:50 to 0:56)

Write **one prompt** about anything in the deck that makes the AI give a **wrong** answer, then prove it with a demo or calculation from the deck. Fill in the table in `answers.md`. Ideas that often work: exact counts from random sampling, the index of a reward (γ⁹ or γ¹⁰?), Grid World values when you *don't* tell it the slip rule, which algorithm is on-policy.

## Exit ticket (0:56 to 1:00) — alone, no AI, chats closed

- **E1.** Name the four things in the agent–environment loop. Which one is the agent's **only** learning signal?
- **E2.** With γ = 0.9, is +10 three steps from now worth more or less than +8 right now? Show the multiplication.
- **E3.** In one sentence: why did the agent on slide 19 avoid walking past the cliff even though the path is shorter?
- **E4.** Why can't we store a Q-table for an Atari game played from pixels, and what replaces it?

Write your answers under "Partner 1" in `answers.md`. Don't compare with Ronan until both are done.

## After class

Make sure your `answers.md` and `ai-log.md` match Ronan's exactly, push to **your own** repo, and submit your repo URL and commit hash on Moodle (see README).
