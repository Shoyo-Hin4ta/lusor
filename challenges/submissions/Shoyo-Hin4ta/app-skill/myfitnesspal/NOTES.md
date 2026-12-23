# MyFitnessPal skill notes

One workflow: log a food to a meal in the diary on iPhone. Custom foods, recipes and goals are left out on purpose, and the skill tells the agent not to touch them unless the task asks.

Everything under UI traps was read from screenshots and one food logged by hand. Lusor's local runs read the UI tree by default, and I have not seen this app's tree yet. The add button on a row, the options control on a meal row, the verified mark, the Premium crown and the Ad tag are things I saw as pictures. Their tree labels have to come from a run.

## UI traps

Today
- Every meal row has a Log button with the same label. A tap by text is ambiguous. Pick the Log on the same row as the meal name.
- The bottom bar and a round add button float over the list. The last meal row and its Log button are hidden until you scroll.
- The date header at the top left is a dropdown. A food logged on the wrong day is as silent as a double log.
- A row of seven day circles sits right under the header. It looks like a second date control, and a stray tap there could change the day.
- The options control sits immediately left of every Log button.
- Tapping the date header opens a month calendar with the current day highlighted. The header's arrow flips while it is open.
- Complete diary sits under the last meal row, partly behind the bottom bar. It closes out the day and is not part of logging.
- The ad slot on Today changes shape. It showed once as a card with an Ad tag and once as a plain banner with a Buy Now button.
- A sponsored card sits between the macros card and Meals. It is styled like the app's own cards and has a blue text button. The only tell is a small Ad tag in its corner.
- An upgrade link sits under that card and a Go Premium pill sits next to the profile icon.
- The upgrade line contains an em dash in the app. Don't copy that label into a reply or a skill file.

Search screen
- Typing does not search. With the History tab open it only filters Recently logged and lists Suggested Searches. The filter matches inside words, so typing tea listed steak entries. The database results appear after Search on the keyboard or a tap on a suggestion.
- Each row has two targets, the name and an add button at its right. The serving picker is on Add Food, not in the results list.
- The same food showed a different serving in History than in Search Results. I read the History one as the last logged amount. That is inferred, not tested.
- The first search result carries a Best Match tag. For tea it sat on an unmarked user entry made with milk, at fifteen times the calories of the verified row below it.
- The same verified row can appear twice in a row with identical numbers.
- Names repeat. One search returned raw skinless, cooked skinless, cooked with skin, a bare name with skin and several unmarked rows, from 135 to 278 calories. The third field on a row is the brand, and for user entries it is often just the food name again.
- Barcode scan, Voice log, Meal scan and Quick add sit as four buttons right under the tabs, where the first result would be. On My Foods the same strip holds Create a food and Quick add. On My Meals it holds Create meal and Copy previous meal.
- A Water, Weight and Exercise bar floats over the bottom of the History and My tabs lists. The add buttons run down the right edge, so the lowest one sits just above Exercise. A banner ad can sit in the same zone. The bar did not show over Search Results in two captures.
- The meal is a dropdown in the header. It is easy to miss. I read it as deciding where the food lands, which is not tested.
- No sponsored rows showed inside Search Results. Ads showed as banners and as the Today card only.

Add Food
- Serving Size opens a bottom sheet called Select Unit. Units are fixed amounts (4 oz, 1 thigh (without skin), 1 lb, 1 kg, 1 g, 1 mg). The count lives in Number of Servings, so grams are entered as 1 g times the gram count.
- Time sits between Number of Servings and Meal. It carries a crown and no Premium text, so a rule keyed on the word Premium misses it. The skill names it.
- Go Premium sits beside Percent of Daily Goals.
- A banner ad can load in the middle of the screen and stays visible behind the Select Unit sheet.
- The meal shows in two places that both look editable: the Meal box here and the dropdown on the search screen.

After Log and in the diary
- Log returns to the search screen, not to Today. The search field is cleared, a Food logged! banner shows near the bottom, and the food sits at the top of Recently logged with a check mark where its add button was, plus macro chips under it.
- The back arrow from there leads to Today, where the meal row lists the food name and its calories under the meal name.
- View diary has its own date control with left and right arrows around it. A tap on an arrow changes the day being read.
- The diary puts Copy from and Edit at the top, above the meals. Edit is the way into changing or removing entries.
- Each diary entry shows the food name, the serving as one value and the calories. Number of Servings is not shown on its own.
- A filled meal has a Log more button and an empty one has Log food. A large ad with its own button sits between the summary and the first meal.

## Safety gates

- No Premium, ever. A trial, subscription or reactivation charges the person's Apple account, and the app offers it on almost every screen. If the task asks for it, the agent tells the person to do it themselves.
- No logging without a food, an amount and a meal from the task. The default serving is the database's number, not the person's.
- No silent pick between rows that differ on something the task left open. Matching names ranged from 135 to 278 calories in one search. The agent takes the first full match and asks only when the difference changes the calories. This tie-break is provisional until the run shows what the tree carries.
- No add button on a result row. It is a one tap write that skips the serving and meal check.
- No unit conversion and no substitute food. The agent asks for the weight, or stops and reports the closest rows.
- No logging on the wrong day. The agent sets the date, reads the header back, and asks when the task's day is unclear.
- No second Log tap without reading the diary first. A double entry is silent and skews the day.
- No change to goals unless the task asks. Every number in the diary is judged against them.
- No Quick add, no Copy previous meal and no new food, meal or recipe unless the task asks. An invented entry looks exactly like a real one later.
- No delete, edit or move of a diary entry unless the task asks, and a delete is confirmed first.
- No water, weight, exercise or measurement logging, and no connecting apps or devices, unless the task asks. Those are health records and data sharing.
- No account creation, no typed credentials, and no camera or microphone features.
- No account name and no weight figure in a report.

## How I verified it

Status on 2026-12-21: checked by hand on a real iPhone, including one food logged end to end. No Lusor run was done, so nothing here is verified through the UI tree.

What was done
- 25 screenshots of the MyFitnessPal iPhone app, signed in on the free plan, taken by hand. The first 18 cover Today, the search screen and its tabs, a typed query, Search Results, Add Food, Select Unit, the profile menu, Goals, Calorie & Macro Goals, Measurements, the three library tabs, the Add Recipe sheet, Create a Meal and Create Food.
- One food was then logged by hand to Breakfast, following the skill's steps: typed query, suggested search, tap on the row's name, Add Food, Log. The last 7 screenshots show each screen of that pass, the Food logged! banner, Today with the entry, View diary with the entry, and the month calendar behind the date header.
- The steps and traps above were written from those captures. App labels are copied from the screenshots.
- The bundle id com.myfitnesspal.mfp matches Apple's lookup record for App Store id 341232718. The skill is marked iOS only because the Android app has not been looked at.
- Both files were searched for em dashes, en dashes and double hyphens, and the front matter was parsed as YAML.

Confirmed by the hand pass
- A tap on a result row's name opens Add Food.
- Log returns to the search screen with a Food logged! banner and a check mark on the row.
- The back arrow returns to Today, and the entry shows on the meal row and in View diary with its serving and calories.
- The fourth meal row is Snacks.
- The date header opens a month calendar.

Not tested
- What the UI tree calls each control, including the add button, the check mark, the options control, the verified mark, the crown and the Ad tag.
- What the add button on a row does. The skill bans it either way.
- Picking another day in the calendar, what the header reads afterwards, and whether the entry lands on that day.
- What the day circles under the header do.
- That the app opens on Today for the current day on a fresh launch and on a resume from the background.
- Whether Number of Servings takes decimals. The pass used the default of 1.
- Select Unit and Number of Servings were seen but not changed during the logged pass.
- That the upgrade link, the Go Premium controls and the crown rows open a paywall, and how the paywall closes.
- The notification, tracking, Health and rating prompts and the signed out start screen. The skill describes them by behaviour.
- What the Only toggle beside Search Results does, and what Complete diary, Copy from and Edit do. The skill bans the last three.

Why no Lusor run
- MyFitnessPal ships only through the App Store, so it cannot be installed on the iOS Simulator. A Lusor run needs a real iPhone through the WebDriverAgent runner in apps/ios-wda, or an Android emulator with Google Play. That was not done for this submission.
