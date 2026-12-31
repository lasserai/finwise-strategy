# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**Method:** A/B Test

**Why:** A standard A/B test is enough here: we're changing one thing, the first session, and need to know whether that change causes more trial users to pick an action. New users can be randomly assigned at sign-up, and one user's onboarding doesn't affect another's, so a more complex method would add effort without a better answer.

_____

## Hypothesis + primary metric

If we guide new trial users straight to an answer about how long their cash will last, then ask them to pick one thing to do about it, instead of landing them on the dashboard, we expect a higher share of them to pick an action in their first session.

**Groups:** All new trial users are randomly assigned at sign-up. Both groups can get the same cash answer and action list. The control group has to find them from the dashboard, while the test group is guided straight to them. Everyone who signs up is counted.

**Primary metric:** Share of new trial users who pick an action in their first session, after seeing how long their cash will last.

**Success threshold:** A 15 percentage point increase in the share of new trial users who pick an action in their first session, compared with the control group. For example, from 20% to 35%.

**Secondary result:** Trial-to-paid conversion. We'll report it, but this test is too small to prove a rise from 2% to 3%.

_____

## Guardrail + read date

- **Guardrail:** Share of new trial users who import financial data within 7 days of signing up. It must not fall by more than 10 percentage points compared with the control group.
- **Read date:** 35 days after launch, no earlier: 28 days of sign-ups, covering four full weekly cycles, plus 7 days so the last users have time to import data.

_____

## Next moves

- **If it clears your threshold:** If import hasn't dropped past the guardrail, ship the guided first session to all new trial users. Then check whether users who pick an action convert to paid more often, and test the weekly cash check next to see if they come back and complete what they picked.
- **If it doesn't:** Don't ship yet. Find where users stopped: entering their numbers, seeing the answer, or picking an action. If the lift is positive but under 15 points, fix that step and retest. If there's no lift, test a different first question than "Will my cash last?"

_____
