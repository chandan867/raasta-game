# Raasta

A learning game for delivery riders. The worker plays Aman, a food delivery rider, and learns the 63 sub-modules of our gig-worker course (7 sections: शरीर, पैसा, घर-परिवार, काम का हुनर, काग़ज़, सोच, लोग) through short missions on a 3D city street. Hindi first, with read-aloud.

This is a **prototype** for testing the learning flow with the team and with partner companies. Numbers marked "(उदाहरण)" in the game are examples and must be checked before any rider sees them.

## Run it

No build step.

- Open `index.html` in Chrome, or
- serve the folder: `npx serve .` and open the printed URL (better on a phone on the same Wi-Fi).

It needs internet once to load three.js (cdnjs) and the Google fonts. Progress is saved in the browser's localStorage, so each device has its own progress. To reset, clear the site data or run `localStorage.clear()` in the console.

## What's in the game

**Learner home** (first screen)
- Level, points, daily streak, "X/55 सीखे", stars.
- One recommended next mission.
- Two tabs:
  - **7 दिन की ट्रेनिंग**: 52 missions split across 7 days, 7–8 a day, each day mixing sections. Day 1 is the Wave 1 foundation (heat, daily number, loan order, door proof, nominee, claim, rumours, km cost). The next day unlocks when every mission of the current day has a star.
  - **हिस्से**: the same missions grouped by the 7 sections. Nothing is locked here.

**A mission** (1–2 minutes)
1. Intro card with the situation.
2. Aman is already riding with an order (hold रेस/ब्रेक, change lanes, follow the turn-by-turn bar).
3. Within about 5 seconds the situation hits: a card, a WhatsApp chat, a phone call, the heat signs, the door-proof camera, the bag seal at pickup.
4. Result: 3 stars if right first time, 2 if right on retry, 1 if he only watched the lesson. Wrong answers show the cost, a short spoken clip on why, and an immediate retry.

**Career mode** (पूरा हफ़्ता खेलो): the full 7-day week with earnings, petrol, heat, complaints, loans and the day-7 bills. Scenarios pop up between deliveries.

**For companies** (कंपनियों के लिए, in English): a live case builder that turns a company's own situation into a playable mission (pre-filled with a security-guard case), an example results table and an illustrative embed snippet.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole game: styles, 3D city (three.js r128), simulation, missions, home, company page |
| `scenarios.js` | Course content. Edit wording and choices here, no code changes needed |
| `art/` | Aman portraits and scene illustrations (generated). 8 `aman_scene_*` files are still stand-ins copied from portraits |

### Editing content in `scenarios.js`

- `RAASTA_COURSE`: the 63 sub-modules `[id, Hindi name]`.
- `RAASTA_LOCKED`: sub-modules shown as "बाद में", with the reason from the course sheet (women's private track, legal or RTO pending, design rules).
- `RAASTA_AUTO`: sub-modules that career mode teaches through game systems.
- `RAASTA_SCN`: scenarios. One entry:

```js
{id:'A3', d:0, f:'card', img:'scene_hub',          // sub-module, career day, format (card | chat | call), art/aman_<img>.jpg
 title:'हब पर चाय और गुटखा',
 text:'साथी राइडर: "चल, एक कटिंग और एक गुटखा..."',  // for chat/call use msgs:['...'] and who:'maa' | 'raju' | 'cust' ...
 ch:[{t:'हाँ, रोज़ का है', r:'what happens (shown in the clip)'},
     {t:'एक चाय, साथ में कुछ खा लेता हूँ', ok:1, r:'why this is right', eff:{fat:-5}}],
 learn:'one line the worker should remember', rare:3}  // rare = "X of 10 riders choose this" (pilot estimate)
```

- `RAASTA_EXTRA`: mission-only scenarios for sub-modules that career mode teaches through systems.

The 7-day plan is the `PLAN` array in `index.html`.

## Known gaps

- **Facts to verify:** amounts marked "(उदाहरण)" (A3 monthly cost, A9 injury payout, B6 refund size, B10 resale value, F7 hub frequency), challan amounts. E4 rights wording needs legal review. A6 assumes the partner app has a free doctor call.
- **Art:** 8 scene illustrations are stand-ins.
- **Testing:** not yet tested on a low-end Android phone (the 3D city is the risk). Tested in headless Chrome at 400 px and 1280 px.
- **Progress:** stored on the device only. No backend, no login.
- **Game certificate:** separate from proof of real behaviour, which the host app has to verify.

## Next step

Port to a web SDK (TypeScript + three.js) that UpAndUp loads in a WebView, with scenarios served from the backend, a host-signed token (pseudonym + language only) and `mission_complete` events carrying module and stars. Not started; waiting on the team's read of this prototype.
