# Help finder: setup and editing guide

A touch-friendly "find help on campus" board for the TV screens in the Guided Learning Center and the Office of Inclusive Excellence. It runs on an iPad mirrored to the TV with an HDMI adapter, and it updates itself from this GitHub repository.

## What's in this folder

| File | What it is | Who edits it |
|---|---|---|
| `index.html` | The page itself: layout, map, iPad mode | Rarely. Only for design changes |
| `data.json` | All the content: promos, needs, resources, hours, map pins | You and your team, any time |
| `.nojekyll` | Tells GitHub to serve the files as-is | Leave it alone |
| `README.md` | This guide | — |

---

## One-time setup (about 20 minutes)

### 1. Put it on GitHub Pages
1. Sign in at github.com and click **New repository**. Name it `help-finder` and set it to **Public**. A free account only publishes public repositories, and this content is public campus information anyway.
2. On the new repository page, click **uploading an existing file**, drag in everything from this folder, and click **Commit changes**.
   - `.nojekyll` is a hidden file on most computers. If it doesn't drag in, skip it. The site still works.
3. Go to **Settings > Pages**. Under "Build and deployment," set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then click **Save**.
4. After a minute or two, the page shows your site address, something like `https://yourname.github.io/help-finder/`. Open it on a computer to check it works.

### 2. Set up the iPad (original iPad Pro)
1. Connect the **Lightning Digital AV Adapter** to the iPad. Run HDMI to the TV, and plug the iPad's charger into the adapter's charging port.
2. Turn the iPad to landscape. Open Control Center and turn on **Rotation Lock**.
3. In Safari, open your site address. Tap **Share > Add to Home Screen**. It's labeled "Help finder."
4. Open it from the Home Screen icon so it runs full-screen without the address bar.
5. **Settings > Display & Brightness > Auto-Lock > Never.**
6. **Settings > Accessibility > Guided Access**: turn it on and set a passcode. Then, in the Help finder, triple-click the Home button and tap **Start**. Students can't leave the page until someone triple-clicks and enters the passcode.

The page switches to iPad mode by itself. To preview iPad mode on a computer, add `#ipad` to the end of the address. To force the regular TV layout, add `#tv`.

---

## Updating content (the everyday part)

1. Go to your repository on github.com and click **data.json**.
2. Click the **pencil icon** (Edit this file). This works on a phone too.
3. Make your change and click **Commit changes**.
4. GitHub republishes in a minute or two. The iPad checks for changes every 5 minutes, so expect the TV to update within **about 5 to 15 minutes**. Nobody needs to touch the iPad.

### Rules that keep it from breaking
- Change only the text **inside quotation marks**.
- Every item in a list is followed by a **comma**, except the last one.
- Don't use straight double quotes inside text. Write `the “Center”` with curly quotes, or skip the quotes.
- If you made a typo, the TV **keeps showing the last good version** and adds a small note at the bottom of the home screen saying the check failed. Paste `data.json` into **jsonlint.com** to find the problem, fix it, and commit again.

### Adding a promo
Copy one promo block, paste it after another one with a comma between them, and change the text:
```json
{ "tag": "Study group", "title": "ECE 201 exam review", "text": "Work through practice problems with a coach.", "when": "Tue · 6–8 pm · GLC", "color": "#2c6b5a" }
```
`color` is the slide's background. These shades all look good: `#2c6b5a`, `#245a6b`, `#4b5f2a`, `#5a3f6b`, `#6b4a2a`.

To retire a promo, delete its block, and make sure the one before it no longer ends with a comma if it's now last.

### Adding a resource
```json
{ "name": "Physics Help Room", "place": "bps", "room": "1248 BPS", "what": "Walk-in help for intro physics.", "url": "https://pa.msu.edu/", "hours": [ { "days": "Mon-Thu", "open": "10:00", "close": "17:00" } ], "needs": ["course"] }
```
- **place** must match a key in the `places` section. That's where its map pin goes.
- **needs** must use keys from the `needs` section: `course`, `write`, `stress`, `food`, `money`, `career`, `access`, `people`, `study`.
- **hours** is optional. Leave it out and the card says "Scan for hours." Days can be `Mon-Fri`, `Tue, Thu` or `Sat`. Times use the 24-hour clock: `09:00`, `17:30`.
- **floor** is optional. Use it only for places inside the Engineering Building. It lights up that floor on the building guide.
- **url** becomes the QR code students scan.

### Adding a map pin (a new building)
Add an entry to `places`. The map is 1000 wide by 600 tall. `x` runs left to right and `y` runs top to bottom. Use the existing buildings as reference points: Engineering is at 640, 470, and the MSU Union is at 340, 70. `labelSide` is `"left"` or `"right"`, whichever keeps the label clear of nearby pins.
```json
"bps": { "name": "Biomedical & Physical Sciences", "x": 560, "y": 520, "walkMinutes": 5, "labelSide": "left" }
```

### Settings worth knowing
- `checkEveryMinutes`: how often the iPad looks for changes. Default 5.
- `idleSeconds`: how long before the screen goes back to the promos after someone stops tapping. Default 60.
- `nightlyReloadHour`: the hour, on a 24-hour clock, when the page fully reloads to pick up design changes. Default 3, meaning 3 am.
- `footnote`: the small line at the bottom of the home screen. Delete the "sample" wording once real rooms and events are in.

---

## Giving your team edit access
In the repository, go to **Settings > Collaborators > Add people** and enter their GitHub usernames. Coaches can then post their own monthly programs. Everyone's edits are saved in the file's **History**, so any mistake can be undone.

## Before launch: placeholders to replace
- Room numbers and floors for the GLC, The Center, the Office of Inclusive Excellence, Women in Engineering, the CSE Help Room and drop-in advising
- Sample hours for the GLC, The Center, advising and the Inclusive Excellence office
- The four sample promos
- Links that point to the general egr.msu.edu homepage: change them to each office's own page

## Troubleshooting
- **The TV shows old content.** Wait 15 minutes. If it's still old, check for the "check failed" note at the bottom of the home screen. If it's there, fix the typo in `data.json`.
- **"Content is loading" never goes away.** The iPad can't reach the site. Check the iPad's Wi-Fi, then open the site address on another device.
- **The QR code is blank.** The iPad is offline. The QR code is drawn by a small library loaded from the internet.
- **To test on a computer before committing:** opening `index.html` by double-clicking won't load `data.json`. Use the GitHub Pages address, or run `python3 -m http.server` in this folder and open `http://localhost:8000`.
