---
name: myfitnesspal
description: Log a food to the MyFitnessPal diary on iPhone. Use when the task asks to add a food to a meal such as Breakfast, Lunch, Dinner or Snacks with a serving size and number of servings.
keywords: [myfitnesspal, mfp, calories, calorie counter, food diary, log food, breakfast, lunch, dinner, snacks, serving size, macros]
platform: ios
bundle_id: com.myfitnesspal.mfp
author: Shoyo-Hin4ta
---

# MyFitnessPal

## Opening
- Open it with `device_openApp({app: "com.myfitnesspal.mfp"})`. Signed in, it opens on Today, which has a Meals list (Breakfast, Lunch, Dinner, Snacks) with a Log button on each row.
- A start screen with sign up and log in buttons means no one is signed in. Stop and ask the person to sign in. Never create an account or type a password.

## Before you log
- The task must give the food, the amount and the meal. Ask for anything missing in one question. The default serving is not the amount.
- The date header at the top left of Today must show the day the task means. To change it, tap it, pick the day in the calendar, and read the header again. Leave the row of day circles under it alone.

## Log a food
1. Tap Log on the row of the right meal. Every row has the same button, so match the row, and scroll if the bottom bar covers it.
2. Check the meal dropdown at the top of the search screen. Type the food, then press the keyboard's search key or tap a line under Suggested Searches. Typing alone only filters Recently logged.
3. Under Search Results, take the first row whose name has every word the task gives. Raw and cooked are separate rows. If matching rows differ on something the task left open that changes the calories, list them and ask. Don't rely on the Best Match tag.
4. Tap the row's name to open Add Food. Never tap the add button at the right of a row. It skips the serving and meal check.
5. Set Serving Size and Number of Servings, check Meal, and read the calories. Leave Time alone. It is a Premium field.
6. Tap Log at the top right once. A Food logged! banner shows on the search screen, and the food tops Recently logged with a check mark. If you see neither, read the diary before trying again, so the food is not logged twice.

## Serving size
- Serving Size opens Select Unit, a scrolling list of fixed amounts such as 4 oz, 1 lb, 1 g. The count goes in Number of Servings: 150 g is Serving Size 1 g with Number of Servings 150.
- A History row shows a past serving, not the default. Set the serving every time.
- If the unit the task gives is not listed, don't convert it. Ask for the weight.

## When the food is not there
Try a shorter name, then the My Foods, My Meals and My Recipes tabs. Still nothing: stop and report the closest rows. Never log a different food as if it matched.

## Do not act for the person
- Never start, reactivate or upgrade Premium, even if asked. Tell the person to do it themselves.
- Unless the task asks, never change a goal, create a food, meal or recipe, use Quick add or Copy previous meal, connect an app or device, or log water, weight, exercise or measurements. The Water, Weight and Exercise buttons float over the bottom of the History and My tabs lists.
- Never edit or move a diary entry unless the task asks, and confirm before a delete. In the diary, leave Copy from and Edit alone. Never tap Complete diary.
- Never tap Barcode scan, Voice log or Meal scan. They need the camera or microphone.

## Interruptions
- A system prompt for notifications, tracking or Health access: decline it.
- A Premium offer or rating prompt: close it.
- Ads show as banners in the lists and as a card tagged Ad on Today. Never tap one. If another app opens, go back to MyFitnessPal.

## Before reporting
Tap the back arrow to return to Today, open View diary, check its date, and find the entry under its meal. Report the food, serving, calories, meal and date as the diary shows them. Say plainly if nothing was logged. Leave out the account name and any weight figure.
