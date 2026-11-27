# The Family Recipe Box

Grandma's cards, Mom's cookbook, and everything we've saved since, in one place the whole family can add to.

**Live:** https://bensim123.github.io/family-recipe-box

## What it does

- **Your own box, plus family boxes.** Everyone gets a private "My recipes" box. Family boxes are shared, and you can be in several. Any recipe can be copied from one box to another, photos included. To copy many at once, tap **Select**, pick recipes (or **Select all** after filtering), then **Copy to…**. Recipes already copied there are skipped.
- **Photograph a paper recipe.** Take a photo of a handwritten card or a cookbook page and the app reads it straight away. It keeps the cook's own wording ("1 stick oleo") and marks unclear words with `[?]`. The photo of the original is saved next to the typed version.
- **Details filled in for you.** When it reads a recipe, the app also picks a category, suggests tags (main ingredient, course, cuisine, holiday, cooking method, diet), and estimates servings and time if the card doesn't say. Anyone can change these or add their own tags. A typed-in recipe can get the same suggestions with one button.
- **Add from a link.** Paste a recipe page's address and the app opens the page, types up the recipe (leaving out the life story and ads) and saves the page's photo as the cover. Most recipe sites include structured recipe data, which is read directly. Pages behind a "checking your browser" wall are read through the reader's text mode instead, and Facebook tracking codes are stripped from links. Allrecipes and its sister sites (Simply Recipes, Serious Eats, Southern Living and others) block outside readers completely, and Facebook and Instagram need you signed in; for those, paste the recipe's text or use screenshots.
- **Type it in** by hand.
- **Photos on any recipe**: the finished dish, the original card, up to 6. The first one is the picture on the recipe card, and you can pick which one goes first.
- **Family memories** on every recipe ("Grandma made this every Easter"). In family boxes, every recipe shows who added it.
- **Comments** on recipes in family boxes: ask a question, share a tip, say how it turned out. You can edit or delete your own comments, and the box owner can delete any. Recipe cards show how many comments each has.
- **A message from the owner** at the top of a family box ("Thanksgiving is at our house this year!"). Only the owner can post, change or remove it. Members can hide it, and it comes back when the owner posts something new.
- **Favorites:** a heart on any recipe, a ♥ Favorites filter, and a **My favorites** list that spans all your boxes.
- **Your own views:** Cards, List or Photos layout; sort A to Z, newest, most viewed, recently viewed by you, family favorites, recently made, or not made in a while; filter by several tags at once; group by category, tag, source or who added it. Save any combination as a named view (for example "Christmas baking") and tap it to switch back. Views are private to each person.
- **Scale & convert:** make ½×, 2× or 3× a recipe, or switch to metric (grams for flour, sugar and butter; ml for liquids). The card's own wording stays under each changed line.
- **Shopping list:** add a recipe's ingredients with one tap. Matching items from different recipes are added together. Tick things off at the store, or share the list by text. Each person has their own list.
- **Made it & ratings:** "I made this today", 1–5 stars, and tweaks ("used less sugar"). Family boxes show the family rating and when it was last made.
- **Cook mode:** one step at a time in big type. It reads each step aloud with the device's own voice (pick the voice and speed), offers timers when a step mentions a time, keeps the screen on, and works hands-free with "next", "back", "repeat", "ingredients", "start timer" and "stop" in browsers that support speech recognition (Chrome, Edge and Safari).
- Search by name, ingredient, tag or note. Filter by where a recipe came from or by category. Tap a tag to see every recipe with it.
- Keep the screen on while cooking, and tick off ingredients as you go.
- **Notifications.** The bell at the top lists what's new in your family boxes: someone joined a box you own, new recipes, memories shared on recipes you added, comments on recipes you added or commented on, and new messages from a box owner. In **Your settings**, choose for each one: off, in the app, or in the app plus an alert on this device. You can also mute a box.
- **Who's here now.** Family boxes show who has the app open right now, and the member list shows when each person was last active. Anyone can turn this off for themselves.
- **Your own look.** Light, dark, high contrast, or match the device; six colors; three text sizes; reduce motion. It follows your account to other devices, and **Reset to the default look** puts it back.
- **Check for updates** in Your settings, like Bookshelf. The app also checks quietly and offers **Update now** when a new version is live.
- Built to WCAG 2.1 AA: checked with axe in every theme and color, keyboard-friendly, with a skip link and screen-reader labels.
- Download a backup of a box (recipes, memories, comments and photos) as a JSON file, and import one into any box.
- Add it to an iPhone home screen from Safari (Share → Add to Home Screen).

## How the family joins

1. Someone starts a family box with **+ Family box**.
2. **Family & settings → Copy link** gives an invite link. The same panel shows the owner who has used the link, when, and whether it was the current link or an older one.
3. Family members open the link and sign in with Google, Microsoft or an email address. They're in.

The owner can make a new link, which stops the old one from working, and can remove people.

## Tech

Built the same way as [Bookshelf](https://github.com/bensim123/bookshelf-app):

| Layer | Choice |
|---|---|
| App | A single `index.html`, plain JavaScript, no build step |
| Hosting | GitHub Pages |
| Sign-in | Firebase Authentication (Google, Microsoft, email and password). Same Firebase project as Bookshelf (`bookshelf-9a848`), so the same accounts work. |
| Data | Cloud Firestore |
| AI | Groq through the Bookshelf Cloudflare Worker (`calm-butterfly-1f95`). `qwen/qwen3.8-27b` reads photos and `openai/gpt-oss-20b` reads pasted text. |
| Recipe links | Pages are opened through the Jina reader (`r.jina.ai`) and photos through `images.weserv.nl`, because browsers can't open other sites directly. Only the public page or photo address is sent. |

### Firestore layout

```
recipeBoxes/{boxId}                 name, ownerUid, members[], memberNames{uid: name}, personal, inviteCode, joinCode, joinLog{uid: {name, at, code}}, notice{text, by, byName, at}
                                    (each person's private box has id p_<uid> and personal: true)
recipeBoxes/{boxId}/recipes/{id}    title, source, sourceDetail, category, url, servings, time,
                                    ingredients[], steps[], notes, tags[], photoIds[], thumb (small JPEG data URL),
                                    addedBy, addedByName, createdAt, updatedAt, updatedBy,
                                    copiedFrom{boxId, recipeId, boxName, addedByName}, importedFrom
recipeBoxes/{boxId}/memories/{id}   recipeId, text, by, byName, createdAt
recipeBoxes/{boxId}/comments/{id}   recipeId, text, by, byName, createdAt, editedAt
recipeBoxes/{boxId}/photos/{id}     data (JPEG data URL, under 850 KB), by, createdAt
recipeBoxes/{boxId}/activity/{id}   type (join | recipe | memory | comment | notice), by, byName, createdAt, and recipeIds/titles/count, to[] (who a comment is for)
                                    or recipeId/title/text/recipeBy
recipeBoxes/{boxId}/presence/{uid}  name, at, here
recipeBoxes/{boxId}/ratings/{recipeId}_{uid}  recipeId, by, byName, stars (0-5), note, made[YYYY-MM-DD], updatedAt
recipeBoxes/{boxId}/stats/{recipeId}         views (goes up by one), lastViewed
recipeUsers/{uid}                   theme{mode, accent, text, motion}, notify{join, recipe, memory, comment, notice}, hiddenNotices{boxId: key}, muted[], showActive, seenAt,
                                    favorites["boxId/recipeId"], recent[], view{layout, sort, group, tags, favOnly, metric},
                                    savedViews[], shopping[], cook{read, voice, rate, listen}
```

Photos are stored in Firestore as compressed JPEGs, so Firebase Storage and the paid Blaze plan aren't needed.

## Setup (one time)

1. **Add the database rules.** Firebase Console → project `bookshelf-9a848` → Firestore Database → Rules. Paste the contents of [`firestore.recipe-box-addon.rules`](firestore.recipe-box-addon.rules) just above the last two closing braces `}` `}` of the rules that are already there, then click **Publish**. This leaves the live Bookshelf rules untouched. **When the add-on changes** (1.4 added notifications, presence and settings; 1.5 added ratings and view counts; 1.7 added comments and the owner's message; 1.8 added the record of who used the invite link), delete the old block, from its `FAMILY RECIPE BOX: ADD-ON` line down to just above the last two closing braces, and paste the new one in its place. ([`firestore.rules`](firestore.rules) shows the complete combined file, but its Bookshelf half is copied from Bookshelf's DEPLOY_README and may be older than what's live.)
2. **Microsoft sign-in** works only if it is already turned on for Bookshelf. Nothing else changes in Firebase. `bensim123.github.io` is already an authorized domain, and the Cloudflare Worker already accepts requests from it.
3. **Turn on GitHub Pages** for this repository: branch `main`, folder `/` (root).

## Limits

- Alerts on your device only work while the app is open, including in a background tab or app. Alerts when the app is fully closed (push notifications or email) need a server, which this setup doesn't have yet. On iPhone, alerts need the app added to the Home Screen.
- The Cloudflare Worker allows one AI request per person every 30 seconds, shared with Bookshelf.
- Hands-free voice commands need a browser with speech recognition and microphone permission. Reading aloud works everywhere.
- A recipe holds up to 6 photos. The reader looks at up to 3 new photos at a time.
- Handwriting reading is good but not perfect. Always read the result over before saving.

## Running locally

Serve the folder on port 3000. The worker and Firebase both accept `localhost:3000`.

```bash
npx serve -l 3000 .
```

## Testing the database rules

`tests/rules.test.js` checks `firestore.rules` against the local Firestore emulator, acting as the box owner, a family member and an outsider. It never touches the live database. It needs Java 21 (`JAVA_HOME` set) and Node.

```bash
cd tests && npm install && npm test
```
