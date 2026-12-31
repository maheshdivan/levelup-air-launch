# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** I recommend launching with conditions using the larger model (Qwen3-4B) with thinking off. In testing, it got 4 of 5 right in 2.1 seconds for $48.34, which is a big jump over the small model (2 of 5 right, even with thinking on at 11.7 seconds and $60.95). Thinking on with the larger model reached 5 of 5, but it took 33.6 seconds and $382, so keeping thinking off with human review on edge cases is the best balance of accuracy, speed, and cost.

**Launch settings:** Model: Qwen3-4B (larger model). Thinking: Off

**What still needs a person:** Request outside policy, missing booking details or complex tricky situations

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 0 of 10 | 71 |
| My best (12 tries) | 7 of 10 | 151 |

My prompt got **7 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
Hotel booking are not refunded. Explcitlt mention no hotel credits
if customer mentioned the amount, For cancelled flights always reply with refund amount or travel credit amount of 120% of booking amount. ,
Always make sure to include amounts, both refund amount and travel credit amounts not the percentages.
Always refund is for 120% only, nothing more or less for cancelled flights.
Reply in few words which are meaningful.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 186.1 | 20.9 | $2.906 |
| Spanish | 5 | 190.2 | 26.4 | $3.222 |
| Hindi | 5 | 239.0 | 152.2 | $10.000 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** {language}

**What changed:** Some of my replies are long in hindi, which increases the token cost

With the challenge 1 prompt, English alone costs $2,906.00 per month. Full expansion costs $6,211.50. My plan adds 30,000 Spanish and 10,000 Hindi emails for a total of $3,102.66 per month. Extra funding needed above $3,000 is $102.66.

### Challenge 2: when to ask a human

**Escalation rule:** There are no travel credit rules by policy, mention, please call customer service to get the details.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | not judged | 555 |
| 300 tokens, a pretend window, the code now | cut | not judged | 282 |
| 300 tokens, a pretend window, your fixed code | in | not judged | 299 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 2 of 5 | 1.6 | 0 | $16.79 |
| Larger, thinking off | 4 of 5 | 2.1 | 0 | $48.34 |
| Small, thinking on | 2 of 5 | 11.7 | 210 | $60.95 |
| Larger, thinking on | 5 of 5 | 33.6 | 267 | $382 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Larger, thinking off**, the most accurate setup within both.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Challenge 1: language expansion**

- My recommendation and evidence: Spanish 25 emails for $3000 bugget and 10 hindi emails for $3000 budget

**Challenge 2: when to ask a human**

- What changed: Try to reply precisly with meaning with less words

**Challenge 3: long chats stay on track**

- What happened at message 8: With a 300-token window and the original code, the policy (system prompt) at index 0 was cut out, so the model replied to message 8 without knowing LevelUp Air's actual rules (it guessed or gave a wrong policy/refund answer).
- What I would do about it: Trimming logic was removed and add the [0] system prompt always with the message so policy is never lost

**Challenge 4: refund amounts are right**

- What the small model got wrong: Small, thinking off: 2 of 5 right (1.6 seconds, $16.79, 0 thinking tokens)  Small, thinking on: 2 of 5 right (11.7 seconds, $60.95, 210 thinking tokens)  Larger, thinking off (your pick): 4 of 5 right (2.1 seconds, $48.34, 0 thinking tokens)  Larger, thinking on: 5 of 5 right (33.6 seconds, $382, 267 thinking tokens)
- Whether my pick changes with a looser time limit: Small thinking on

