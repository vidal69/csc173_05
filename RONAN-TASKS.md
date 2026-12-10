# Ronan's tasks (Partner 2)

You own **Station B** (round 1) and **Station D** (round 2). Use your own AI chat and keep your own AI log (Partner 2 table in `ai-log.md`).

Deck: https://jjmmontemayor.github.io/csc173-1s-2026/lecture/CSC173-Deep-Reinforcement-Learning

## Warm-up (0:00 to 0:04) — no AI

Answer alone, then compare with Vidal. Write yours under "Partner 2" in `answers.md`.

- W1: In supervised learning someone gives you the right answer. What does an RL agent get instead?
- W2: The agent can get +2 now or +10 nine steps later. At what γ does it stop waiting for the +10? Guess: γ ≈ ___
- W3: In a 3×3 grid where every move has a 10% chance to slip, would you walk next to a cliff or take a longer path through the middle? Why?

## Round 1: Station B, Agent components (slides 10 to 13), 16 min

**1. Explore (no AI)**
- **B1.** Slide 11: with the **deterministic** policy, sample 100 actions. Then switch to **stochastic** with π(Right∣s₅) = 0.7 and sample 100 **twice**. Write down the counts each time.
- **B2.** Slide 11: set π(Right∣s₅) to 0.5, then to 1.0. What happens to the arrows on the grid?
- **B3.** Slide 12: in the maze picture every step costs −1. What is the value of the cell right next to the trophy? Of the cell where the agent starts? What does a value of −8 mean in steps?

**2. Ask (paste slide text where it says so)**

> Here is a slide from my lecture: "[paste slide 12 text about V and Q]". Explain the difference between Vπ(s) and Qπ(s, a) with a small grid example. Then explain why an agent with Q can choose actions without knowing the environment's transition probabilities, but an agent with only V cannot.

> If π(Right∣s₅) = 0.7 and π(Up∣s₅) = 0.3, and the agent samples 100 actions, how many will be Right?

Your own prompt (idea): ask whether the robot on slide 5 is model-based or model-free, and what it would need to become model-based (slide 13).

**3. Verify**
- Compare the AI's "how many will be Right?" answer with your counts from B1. Does it say **exactly** 70 or **about** 70? Which is correct, and why?
- Check its model-based / model-free answer against the definitions on slide 13.
- Mark each answer ✅ / ❌ / ❓ in `ai-log.md` and write why in `answers.md`.

**4. Summarize:** 3 bullets in your own words.
**5. Quiz:** 1 question for Vidal that he can check on a slide. Put the answer at the bottom of `answers.md`.

## Teach-back 1 (0:20 to 0:27)

- **You teach (3 min):** explain Station B using your 3 bullets and **at least one demo** from the slides. Don't read from the AI.
- **You listen to Vidal's Station A:** pick **one** claim he makes, check it on the slides, write ✅ or ❌ with your initials. Then answer his quiz question **without AI**.

## Round 2: Station D, Going deep (slides 22 to 27), 16 min

**1. Explore (no AI)**
- **D1.** Slide 22: press *Show the greedy action per state*. Write down the greedy policy. Which state is a tie?
- **D2.** Slide 23: set the grid side to 100 and write down the number of Q-values. Set the screen pixels to 84 × 84 and write down the number of possible states.
- **D3.** Slide 24: step through the actor and critic. Which network outputs a single number, and which outputs a probability for each action?
- **D4.** Slide 27: highlight *Actor-Critic*. Which algorithms light up?

**2. Ask**

> Here are two tables from my lecture: "[paste the slide 26 and slide 27 tables]". Explain in simple terms (1) why value-based methods like DQN are restricted to discrete actions, (2) what experience replay and target networks do in DQN, and (3) why REINFORCE has high variance. Keep each answer under 80 words.

> How many different 84×84 grayscale images are there if each pixel has 256 levels? Give the answer as a power of 10 and show how you got it.

Your own prompt (idea): ask which algorithm from slide 27 you would choose to teach a robot arm to reach for a cup, and why.

**3. Verify**
- Compare the AI's power of 10 with slide 23.
- Check the AI's algorithm explanations against the *Key Advantage* and *Key Disadvantage* columns on slide 26.
- Does its robot-arm recommendation match the *Use Case* column on slide 27?

**4. Summarize:** 3 bullets. **5. Quiz:** 1 question for Vidal, answer at the bottom of `answers.md`.

## Teach-back 2 (0:43 to 0:50)

Same as teach-back 1: teach Station D, then check **one** claim from Vidal's Station C and answer his quiz question without AI.

## Catch the AI, together with Vidal (0:50 to 0:56)

Write **one prompt** about anything in the deck that makes the AI give a **wrong** answer, then prove it with a demo or calculation from the deck. Fill in the table in `answers.md`. Ideas that often work: exact counts from random sampling, the index of a reward (γ⁹ or γ¹⁰?), Grid World values when you *don't* tell it the slip rule, which algorithm is on-policy.

## Exit ticket (0:56 to 1:00) — alone, no AI, chats closed

- **E1.** Name the four things in the agent–environment loop. Which one is the agent's **only** learning signal?
- **E2.** With γ = 0.9, is +10 three steps from now worth more or less than +8 right now? Show the multiplication.
- **E3.** In one sentence: why did the agent on slide 19 avoid walking past the cliff even though the path is shorter?
- **E4.** Why can't we store a Q-table for an Atari game played from pixels, and what replaces it?

Write your answers under "Partner 2" in `answers.md`. Don't compare with Vidal until both are done.

## After class

Make sure your `answers.md` and `ai-log.md` match Vidal's exactly, push to **your own** repo, and submit your repo URL and commit hash on Moodle (see README). You need your own CSC173 repo with an `activities/05/` folder holding the same two files.
