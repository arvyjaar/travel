---
name: plan-trip
description: Rules and steps for planning the Bosnia motorcycle trip from Vilnius. Use when planning, changing or checking the route, any day of the trip, overnight stops or hikes.
---

# Motorcycle trip planning

Every day in the plan must follow every rule in this file.

## Steps

Before planning or reviewing a route, read `personal/riders.md` relative to this SKILL.md. Apply the riders’ limits and bike capabilities to the route, walks and schedule. Keep personal details out of tracked files. If the profile is missing, ask only for details needed for the task.

1. **Check for missing information.** If the task needs a detail that neither this file nor the trip files give, ask the user for it before planning. Do not guess.
2. **Outline the whole trip first.** If `01-overview.md` does not exist in the project folder, create it before planning single days. It lists, for each day: date, day type, start, overnight stop and rough distance. It covers the transit days out from Vilnius, the riding days in the region, rest days (at least one per week) and the transit days back.
3. **Plan each day.** Research online, preferring recent sources, and fill in every item under "What each day's plan must include". Save each day as `days/day-NN.md` (for example `days/day-03.md`). If a day changes the start or overnight stop, update `01-overview.md` and the neighbouring days to match.
4. **Check the day against every rule.** Go through each section of this file. A day is done only when every checklist item is present and no rule is broken. If a rule cannot be met, say so at the top of the day's file and explain why.
   Layout self-check before saving:
   - Ride tables use exactly `Leave | Tap to navigate | At the stop`.
   - Every Leave cell reads `HH:MM · place`.
   - Every At the stop cell has 10 words or fewer.
   - At most three lines between the status line and the first ride table.
   - No Google Maps link has more than three waypoints.
   - The lodging section is `## Tonight` and starts with place · number of nights.
   - Previous, next and overview links resolve.
5. **Verify every new or changed link after saving.** Check the final links in the overview and day files, including edits to labels or surrounding instructions. Skip phone links.
   - Open each web link and follow redirects. Confirm the final page loads and supports the stated purpose. An HTTP 200 response alone can hide a generic homepage, error or access challenge. Check local files and heading anchors against the saved Markdown.
   - For maps and tracks, cross-check the actual place, address or coordinates against an independent source such as the operator or park authority. Confirm the pin serves the intended stop, including the correct entrance, parking area or side of the road where relevant.
   - Inspect the route from the intended start through the stops in order. Check travel mode, road choice and destination. Overnight navigation should go directly to the stay without replaying earlier waypoints.
   - Fix and retest broken or misleading links, or remove unnecessary ones. If access or the exact location or route remains uncertain, label that limitation beside the link and report it. Use a landmark pin instead of directions when the route cannot be verified.

## Safety first
Safety beats distance and schedule. Never plan a day that forces the riders to hurry: if a day is tight, cut a stop or shorten the route instead of raising the pace.

## Trip basics
- Start and finish: Vilnius.
- Dates: Saturday 2027-08-28 to Friday 2027-09-10 (14 days), so the weekend is free to rest in Vilnius. Plan to reach Vilnius late on Friday evening. Leave any extension to the riders to decide on the road.
- Units: km, kg, °C, 24-hour clock.

## Destination
- Bosnia and Herzegovina, focused on nature: mountains, canyons, rivers, lakes, nature-oriented roads. Cities are not a priority.
- The riders visited Tara and Durmitor (Montenegro) before and were not impressed by Bosnia's cities on an earlier trip. Skip Tara and Durmitor; find the places they missed.
- Cover less ground and stay longer in fewer places. If there is spare time, add something nearby.

## Transit
- Three transit days each way between Vilnius and Bosnia.
- Route transit days past something worth seeing (scenic roads, a nice town or landscape for the overnight stop).

## Estimating times
- Average speeds: motorway 120–130 km/h, B-roads 50–80 km/h (use the lower end on mountain roads), gravel 20–25 km/h.
- Let the riders decide when and where to refuel based on actual range. Keep break time in the estimates. Omit scheduled fuel stops, station pins and fixed refuelling intervals from the plan and previews. Before remote stretches, remind riders to check both bikes have range for the route and a retreat.

## Hiking and walking
Plan around the limits of everyone joining the walk.
- Trails: 10–15 km per day. Steep hills and uneven ground are fine; adjust for endurance and mobility.
- City walks: 13–18 km per day.

## Daily schedule
- Normal days: leave at 09:00–10:00.
- First day: leave Vilnius at 07:00–07:30.
- Last day: may also leave at 07:00–07:30 to cut riding after dark.
- Arrive at the overnight stop at least 1 hour before sunset.
- In bed or tent by 22:00, asleep by 23:00.
- Last day only: reach Vilnius by 22:00–23:00 local time at the latest; earlier is better. The sunset and bedtime rules do not apply on arrival home.
- Ride at a medium pace and allow time for stops: coffee, snacks, views, chats.

## Day types
- **Transit days:** 50–70% motorway. May go over the normal daily distance.
- **Travel days:** up to 450 km, with no minimum. Plan by riding time, not distance: on slow mountain roads and gravel, fewer km is fine. Prefer B-roads. Up to 50 km of packed gravel per day, manageable for both riders on their loaded bikes.
- **Rest days:** about one per week. Place each where rest is due, for example after long or demanding days, and where the base is a good place to spend a whole day. Treat the week as a guide, not a calendar rule. No riding at all: the bikes stay parked. Hikes and walks start from the overnight stop.

## Overnight stays
- Require secure overnight parking for both motorcycles at every overnight stop, including backups. Verify a locked garage, a courtyard locked overnight or equivalent controlled access. At campsites confirm both bikes can stay inside the secured grounds, preferably beside the tents, or in secure storage.
- Exclude street parking and unrestricted public lots. A listing for private parking, fencing or CCTV alone does not establish overnight access control. If evidence is missing, label the option **security unconfirmed**, provide a contact and ask specifically where both bikes can stay and how access is restricted overnight. Keep it conditional until verified.
- Mix campsites and guesthouses (or similar).
- For campsites, check the expected night temperature for the dates and choose the altitude to match:
  - Hard limit: the night low must not go below +2 °C. Never camp where it might.
  - Soft limit: aim for night lows of +8 °C or warmer. Colder than that is allowed only with a good reason (for example, an exceptional spot), and the plan must say so.

## Interests
- Nature trails, hiking, walking.
- Villages, old towns, authentic local places.
- Prefer roads with sustained views of mountains, open plateaus and valleys from the bike. When choosing between similar routes, favor open scenery over long forest sections where trees block the view.
- Avoid detours for minor sights such as a lone stone tower, a small bridge or a viewpoint that offers much the same view as the road. Include these only as optional stops directly on the route with easy access and safe parking for both bikes. Skip them if the approach is rough, parking is awkward or the walk is difficult.
- Delicious local food and street food.

## Phone layout for day files

Use the following templates. Replace placeholders, omit irrelevant sections and keep the title, navigation, summary and route in this order. The first screen should tell a rider where to go next. Keep background research below the ride.

### Riding and transit days

```markdown
# Day N · Weekday D Mon YYYY · Start → highlight → overnight stop

[← Day N−1](previous.md) · [Overview](../01-overview.md) · [Day N+1 →](next.md)

## Today’s ride

**Travel or Transit · ~X km · ~Y h riding · Gravel Z km or Motorway N% · HH:MM–HH:MM · Arrive by HH:MM · Sunset HH:MM**

**Today** · We ride from [start] via [highlight] to [overnight stop]. [Key decision or cutoff.]

[Preview · start → finish](fixed-route-url) · Find where you are in the first column and tap across.

[Essential decision or safety check](#before-leaving) · [Alternative](#alternative) · [Tonight](#tonight)

| Leave | Tap to navigate | At the stop |
|---|---|---|
| HH:MM · Guesthouse | [Pass road](directions-url) | Pass through · Stay on the scenic ridge road. |
| HH:MM · Pass | [Visitor parking](directions-url) | View · Waterfall, 10 min walk each way. |
| HH:MM · Visitor parking | [Room](directions-url) or [Camp](directions-url) | Sleep · Check in by HH:MM. |

## Before leaving
## Alternative
## Gravel and rain
## Viewpoints
## What to avoid
## Food
## Tonight
## Sources
```

- Always title the lodging section `## Tonight` so links stay stable. For a multi-night stay use `## Tonight · 2 nights` on the arrival day and `## Tonight · night 2 of 2` on the next day. Its first line is bold: place · number of nights (for example `2 nights (2–4 September)` or `night 2 of 2`). Then one line per option: name · phone · security confirmed or unconfirmed · navigation link.
- Include Gravel and rain, Viewpoints, What to avoid and Food only when they hold something useful for that day. Omit a section rather than fill it with generic text; the landmine warning in Bosnia always goes under What to avoid.

- In the status line show Gravel only when the day has gravel; on transit days show Motorway N% instead.
- Read the first screen as a rider briefing a companion. In one sentence say where we start, what makes today worth riding, and where we finish. Put the key route choice or cutoff beside it.
- In every ride table, including alternatives, use the exact headings above. **Leave** gives departure time and current place. **Tap to navigate** names the next destination. **At the stop** uses 1–10 words total, including the purpose. Start with “Pass through” for routing points. For a real stop name what to expect, such as a view, walk, lunch, border or bed. Mark intermediate steering points with “via”. Make decision points and turnaround times explicit.
- A rider reopening the phone mid-ride should find their current place without reading earlier rows. Match each arrival to the next departure. Include the approach, return to the bikes and final overnight stop. Keep turn details, longer parking notes and research below the table. Preserve essential safety warnings at the decision itself.
- Show motorway share on transit days. Distinguish the planned arrival from the daylight cutoff. For the final ride home show local time zones and the agreed arrival window. Omit the next-day link and lodging at home.
- Give the full ride preview a fixed origin. Include the same stops in the same order as the live rows, excluding walks. If needed, use adjoining previews with explicit endpoints. Label any unverified segment and provide a safe alternative. Never imply that a map pin verifies road access.
- Keep waypoints in every Google Maps link to the minimum: real stops, plus only those routing points needed to force the intended road. Drop any point the route passes anyway. Aim for at most three; a phone browser ignores more (Google Maps URLs reference, 2026). If a preview truly needs more, split it into adjoining previews.
- Keep the main ride in one chronological table. Every live Google Maps directions link starts from the phone's location, with no origin and at most three intermediate waypoints. Label walks and use walking mode. End a walk back at the bikes. Route to parking or an entrance where known and label approximate pins.
- Between the status line and the ride table allow at most three lines: the Today sentence, one key decision or cutoff with its links, and the preview. Move everything else below the table.
- Put only critical choices above the table. Give a separate schedule below for a different starting point or a major alternative. Use the same column labels. State when to switch, where to rejoin, and how the next day starts. Keep short variants in a sentence when possible.
- Include the overnight options, parking checks, food, restrictions and dated sources below. Verify previous/next links, overview anchors, table formatting and preview continuity after edits. Check both accommodation options against the following day's start.

### Rest and hiking days

```markdown
# Day N · Weekday D Mon YYYY · Base or walk

[← Day N−1](previous.md) · [Overview](../01-overview.md) · [Day N+1 →](next.md)

## Today’s plan

**Rest day · 0 km riding · Both bikes stay parked**

| Time | Plan |
|---|---|
| Morning | Breakfast · Optional canyon walk from the guesthouse. |
| Lunch | Food and fallback. |
| Evening | Dinner and tomorrow’s preparations. |

## Optional walk
## Tonight
## Sources
```

Use “Today’s walk” for a planned hiking day. Include a trail link, distance, ascent, turnaround, meeting plan and weather alternative when relevant. Use broad time periods and 1–10 word descriptions for recovery days. Put details below. Link to the existing overnight arrangements and preserve the overview anchor.

## What each day's plan must include
Research every item online. Base each fact on the newest sources you can find, judged by the date of the review, comment, report or page update, not by search ranking:
- Road conditions, closures, opening hours, prices and accommodation: use sources from the last 2 years. If only older ones exist, say "unconfirmed, newest source YEAR" next to the fact.
- When sources disagree, the newer one wins, unless the older one is official and the newer one is a single comment.
- In the Sources list, give each URL its date (year at least).
- Day type (transit, travel or rest), distance, and departure and arrival times that fit the daily schedule.
- Overnight stop: name, type, parking location for both motorcycles, overnight access controls, evidence and any confirmation still needed.
- Route with road numbers, including recommended scenic roads.
- Rain alternative: for every gravel section, a paved alternative with road numbers to use if it is raining or the gravel is still wet from earlier rain.
- Variants: one main route with a fixed start and overnight stop, plus one or two optional variants within the day (for example, gravel or scenic versus faster paved, hike versus town walk, or a detour to a viewpoint or village). For each variant, give the extra distance and time. Every variant must still reach the overnight stop at least 1 hour before sunset.
- Viewpoints and points of interest.
- What to avoid that day: roads, activities, behaviour. In Bosnia this always includes landmine risk: stay on marked trails and used roads, and check off-road sections against the official mine maps.
- Food: good places to eat along the route and at the overnight stop. Mention a local dish or street food only when the area has something special; the cuisine is similar across the region, so repeating dishes is fine. Note any food or places to avoid (tourist traps, food-safety risks).
