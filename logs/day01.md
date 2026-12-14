# Day 1: Setup, strings and numbers (2026-12-14)

Watch: Corey Schafer, "Python Tutorial for Beginners" videos 1-6.
Type the code yourself while watching.

## Tasks
- [ ] Video 1: install Python 3 and an editor. Check with `python --version` (Mac: `python3 --version`)
- [ ] Video 2: strings. Save practice as `strings_practice.py`
- [ ] Video 3: integers and floats. Save practice as `numbers_practice.py`
- [ ] Video 4: lists, tuples and sets. Save as `collections_practice.py`
- [ ] Video 5: dictionaries. Save as `dicts_practice.py`
- [ ] Video 6: conditionals and booleans. Save as `conditionals_practice.py`
- [ ] Exercise A: `secret_inspector.py`
- [ ] Exercise B: `bayes_by_hand.py`
- [ ] Exercise C: add the decision rule to `bayes_by_hand.py`
- [ ] Fill in "What I learned"
- [ ] Commit and push

## Exercise A: inspect a string
Use the made-up value `key = "  FAKE_sk_test_9f8a7b6c5d4e  "`. Never commit a real key.
1. Remove the surrounding spaces.
2. Print its length.
3. Print whether it starts with "FAKE_".
4. Print whether it contains "test" (ignore upper/lower case).
5. Print it masked: first 4 characters, then ****, then last 4. Use an f-string.

## Exercise B: reproduce my agent's maths
Using only variables and arithmetic:
- prior odds = 0.15 / 0.85
- multiply by 0.80/0.30, then 0.10/0.55, then 0.50/0.30
- probability = odds / (1 + odds)

Print it rounded to 4 decimals. Expected: 0.1248 (case 4 in [predictions.csv](https://github.com/Hussain1204/ai-native-ai-engineering/blob/main/week1-secret-detection-agent/deliverables/student-project/results/predictions.csv)).
The agent ignored this case although its simulated state was "live". Write one line on why.

## Exercise C: a first decision rule
Take the probability from Exercise B. Print "ignore" if it is below 0.15,
"verify" if it is 0.60 or less, and "remove" otherwise.

## What I learned
1.
2.
3.

## What confused me
-
