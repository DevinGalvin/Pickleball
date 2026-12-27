# Pickle League

Weekly pickleball league app: check-in, court rotation, tap-to-score, standings, playoffs, history.

- Static page, hosted on GitHub Pages.
- Data lives in one Firebase Realtime Database document (`/league/data`). Any phone with the link can view.
- Two tiers. The group PIN (`/pin`) runs a night: check in, score, end the night. The organizer code (`/admin`) fixes saved scores, deletes nights, edits the roster and runs the season. See `RULES.md`.
- Each phone is asked "Who are you?" once. Your name sits top right; tap it to see your role, who the organizers are, and to become one.
- Install on a phone: open the link in Safari, Share, Add to Home Screen.

## Editing the app

`rally-night.html` is the source (the Claude artifact is a stale copy). `build-live.py` adds the Firebase sync, the group and admin PIN gates and the PWA head and writes `index.html`. Edit the source, run `python3 build-live.py`, commit both, push.

## Type standard

The heavy display face (Barlow Condensed 800) comes in four sizes, set as variables at the top of the stylesheet. Use these and no others:

| Token | Size | For |
|---|---|---|
| `--t-hero` | 34px | The one big number on a screen, in the hero card only |
| `--t-title` | 24px | Page titles and a card's main number |
| `--t-num` | 20px | Numbers in rows, tiles and lists; buttons |
| `--t-tag` | 13px | Small caps tags |

- Player names are never in the heavy face: body face, weight 600, 15 to 24px.
- At most one hero-size number per screen.
- Exception: scoring on Game Night (names on the court, the score sheet and its pad, the result stamp) is sized to be read at arm's length, and the header logo is the logo.

## Color and captions

- Lime is the app's highlight: records, streaks, the leader's bar, the tab you are on. Mint and red are for +/− only. A card never mixes lime and mint.
- Sentence captions under a name or number use `--sub` at 14px (13px inside the check-in tiles and the matchup bar). `--mute` is for small caps labels.
- Bar cards share one name column and one number column, so their bars start and end on the same lines.

## Screen height on iPhone

An iPhone home-screen install can report a page a status bar shorter than the screen (from launch, after the keyboard, or on the way back from another app), which leaves a dead band under the tab bar. The reported height comes and goes, so the app doesn't trust it: in an iPhone home-screen install in portrait the shell is always sized to the screen (`--app-h`), and the page is put back at the top whenever the app comes back. iPhone only; on Android the screen is taller than the page on purpose.

Press and hold the PICKLE logo for a readout of the numbers behind this (build, screen, page, safe areas, scroll, whether the fit is on). Tap it to close.

## Check-in order

The roster shows "In" on top and "Not yet" below, each alphabetical. Tapping a name moves it to its group right away: the tile lifts and flies to its spot, the others slide to make room, and it lands with a lime ring (no animation with Reduce Motion on). Changes from another phone animate the same way. Two people tapping at the same moment is rare enough that instant feedback wins over keeping tiles still.

## Live everywhere

Every score reaches every phone as it is saved, and whatever screen a phone is on redraws with it: Standings (all three views), the player page, the Playoffs preview, History, the night page.

- Records count tonight's games as they are scored. The one exception is the Night MVP race: an MVP is awarded when the night is ended, not before. The player page's MVP count follows the same rule.
- A live update never moves the page. Only going somewhere (another tab, a drill-in, tapping the tab you are on) scrolls to the top.
- Coming back to the app after more than a few seconds away drops the connection and dials again (build-live.py), because iOS can leave a home-screen app on a dead socket showing old scores.

## Motion

Motion in the app shows what changed; none of it is decoration, and all of it is off with Reduce Motion.

- Rank-change moment: the first time a phone opens Standings after a night (Rating view), the table is drawn as it stood before that night, then moves to where it stands now. Rows slide, numbers roll, the ▲▼ arrows pop, climbers get one lime ring. Once per night per phone.
- Rolling numbers: a Standings number that changed since that view last showed it rolls to the new value (after a night, or on Tonight after a game).
- Next game handoff: when a score is saved on a one-court night, the next pairs rise out of "Up next" into the matchup bar. Every phone sees it, not only the scorer's.
- Toggles: the highlight slides between options.
- Night recap sheet: your record first, the +/− rolls up, then the tiles, then the MVP line. About a second and a half.
- Records: bars grow, dots and balls count in and the week-by-week lines draw, each time History is opened. The drawing inside each panel waits until the panel scrolls into view, so the ones below the fold are not finished before anyone sees them. Only the drawing waits: the card, its title, names and numbers are always visible, so the page never looks like it ends at the fold.
- Rule for anything new: an animation that plays on arrival starts when its element is on screen, not when the page loads.

## Partner history

Before each game, under each pair's names on the matchup bar: their record together this season, tonight included ("3–0 together"), or "First game together". Gray on purpose, never green or red, so nobody is labeled the losing pair before the game. It goes away once the score is saved.

## Up next

"Up next" is drawn once and saved, so every phone shows the same matchups and the next game starts with exactly those. It's redrawn only when what it came from changes: someone leaves or arrives, the court count changes, or the game on court is swapped or redrawn.

## Courts

With 8 or more checked in, the check-in screen offers a second court. It is never on by default because that court isn't always free. Two courts play as rounds: both scores go in, then the next round is drawn. Flip it on or off mid-night from the Players screen; any score already saved in the round is kept.

## Playoffs

- An organizer starts them from the Playoffs tab; the night then runs on Game Night under the lime PICKLE PLAYOFFS header.
- Who gets in (`PO_MIN`, `PO_REG`): play half of the season's nights to be eligible and three quarters to be a regular (4 and 6 of 8; the bar moves with the nights played so the preview works all season). Regulars get in first, by rating; everyone else who is eligible takes the spots left, by rating. The ones who get in are then seeded by rating. A player short of the minimum sits out, even if he is at the court. The Playoffs preview spells this out under "Who gets in" and lists who is short.
- 8 or more eligible at the court: a bracket. The top 8 in that line, seeded by rating, make four teams: #1+#3, #2+#4, #5+#7, #6+#8. Semis are 1 v 4 and 2 v 3, best of 3. The final is best of 3 too, winner takes all. Anyone ranked below 8 sits out; a late arrival only fills a team that lost a man.
- Every playoff game is on court 1; the second court isn't offered on playoff night. The semis take turns, one game each (the semi with fewer games goes next), so every team rests between games.
- The strip under the header shows each series score and opens the bracket. The Playoffs tab draws the bracket all season (as a preview), during the night and after it, with the current match game by game.
- Fewer than 8: the older format (everyone plays everyone, then a best-of-3 final; split or snake pairing from Settings).
- How: `tonight.po.fmt` is `'b'` for a bracket. Matches 0 and 1 are the semis, `'F'` the final. Everything else is worked out from the games.

## Late arrivals and hand-picked games

- Running late: under the check-in roster, "Anyone running late?" marks a checked-in player as late. He counts as coming but is never drawn. On the court screen he shows in the Sitting panel with "Here now"; one tap puts him in the next draw, level with whoever has played least so he isn't run every game to catch up.
- Drawn but not there: Change on the matchup, "Someone isn't here yet", marks him late and redraws that game.
- Pick the players: Change on the matchup, "Pick the players". Two taps for Side A, two for Side B. It counts in the rotation like any drawn game.
- Leaving or arriving mid-night: "Who's here" on the court screen has "Someone's done for the night" and "Someone just got here". Neither sends anyone back to check-in. Tapping a name in the Sitting panel also offers "Done for the night".
- A night nobody ended: from 6am the next morning, the first phone to open the app is asked to save it to History (or clear it if nothing was scored).

## Guests

- A guest is a one-night sub. On check-in, "+ Add a player or guest" asks for a name, then "Joining the league" or "Guest, just tonight". Mid-night, "Who's here" has "A guest just got here". Anyone with the group PIN can add one.
- He plays in the rotation like anyone else and shows on that night's board with a GUEST tag. He is never in the standings, Night MVP, the records, partners, rivals or Season Wrapped. Everyone else's games with him count as usual.
- How: guests live in `tonight.guests` (never in the roster) and each game one plays is stamped `gu:[name]`. `tally()` skips a stamped player unless asked for the whole night. The list empties when the night ends.
- Added to the league by mistake: an organizer presses and holds his name on check-in and picks "Make him a guest". The games he already played get the `gu` stamp and he leaves the roster, so he is treated as a guest from his first game. Offered only while all his games are on one night (tonight or a saved one), never on playoff night.
- No guests on playoff night. A game with a guest in it can't be the Longest game record.

## Season Wrapped

- The night recap for a whole season: champions (from the playoff night), final standings, then awards: most Night MVPs, most improved (rank at the halfway point against the final rank; needs 4 nights and a climb of 2+ spots), iron man, dream team (3+ games together), hot hand, best night. "Your season" shows when the name on this phone played: finish, record, best night, MVP nights, best partner, nemesis, favorite victim.
- Nothing is stored. It is worked out from that season's saved nights, so a corrected score corrects it. With no playoff night the top card is the season winner.
- Where: ending a season lands the organizer on it. Every other phone gets a sheet once, the next time it opens the app (`pickle-wrapped-seen` on the phone; not during a night, not after 14 days, `WRAP_DAYS`). It stays in History: the latest one above Records, each one above its own nights under Nights.
- Play the playoffs before ending the season, or the wrap has no champions.
- Share to the group sends the results as text.
- Type: names in the body face, award values too. The display face is only on the page title, the hero number and the standings column.

## Champions banners

- Every finished season that crowned champions gets a banner at the top of Playoffs, newest first. One banner hangs centered; with more they sit side by side and scroll. Tap one to open that season's wrap.
- Drawn in the page (no image): rod, pointed bottom, stitched trim, court blue, with the header's own ball as the emblem. Only CHAMPIONS is in the heavy face.
- Hidden while a playoff night is running. Nothing is stored: it comes from the same season facts as the wrap.

## Night recap

- Tapping a night in History opens its recap. "The night" is the same for everyone: Night MVP, the final board, the closest game and the biggest win, best pair (3+ games together), beat the spread, standings movers, then every game. "Your night" shows only when the name on this phone played: record, games in order, best partner, +/- next to each partner, and the standings move.
- Nothing is stored for the recap. It is worked out from the saved scores, so a corrected score corrects it.
- Share to the group sits under "The night" only and sends one picture of the night. "Your night" has no share button. Where a phone can't share pictures it copies the night as text.
- The recap sheet: the first time a phone opens the app after a night ends, it shows that night once, then "See full recap". Only the latest night, only if that name played (a phone with no name gets the night's MVP), never once the next night has started or after 3 days (`RECAP_DAYS`), never for a playoff night, and never twice (`pickle-recap-seen` on the phone). The phone that ends the night lands on the full recap instead.

## Stats

- Player page: current streak, record over the last ten games, and nights finished as Night MVP.
- Rivals on the player page: Nemesis (the opponent he has the worst record against) and Favorite victim (the best). Same sample rule as partners: 3+ games against, and only a losing or winning record counts.
- Standings arrows: a small ▲2 / ▼1 under the rank shows the move since the last night (season view only, from the second night on). No arrow means no move or a first night.
- Standings sort: a Rating / Win % toggle. Rating is the standings (it seeds the playoffs) and what the page always opens on. Win % re-sorts the same rows and swaps the right-hand number; the number on the left stays the rating rank in both views.
- Standings sparkline: a small gray line in each row is that player's running +/- over his last 20 games (`SPARK_GAMES`). The end dot is green or red for the net over that stretch. Season view only; no line until 3 games.
- History always opens on Records (Nights is the other half of the toggle). Records is an infographic of nine panels: streaks (longest win streak, hot hand), Night MVPs, top nights (the five biggest single nights by anyone, with the date, plus nights only), partners (Dream team: the best win record for a pair with 3+ games together; before any pair has 3, the pair closest to it), the longest game, and the bagel shop (each 11-0 game listed by the team that served it, newest first, latest five), plus the three below. Records only names a player for something good: the cold spell, worst night, Bad chemistry, Heartbreak and bagels eaten were taken out (Dec 2026) because they kept landing on the same struggling players. For the same reason the player page shows a streak only while it is a win streak; on a losing run that tile shows games played. The Best night tile is hidden while a player's best night is still a minus night. It covers all seasons and counts tonight's games as they are scored (see Live everywhere). Shapes and type only: no player faces. Player names are in the body face, here and in the night recap; the display face is for numbers and page titles.
- Week by week (top of Records): each player's rating after every night of the season, tonight included, so the space between two lines is the real gap between two players (it used to plot rank, which spaced everyone evenly). One line is lime (you, or whoever you tap on the right), the players right above and below him in the standings are a little brighter, and the rest are gray on purpose, because eight colored lines can't be read. Names keep their Standings rank and sit level with their dot; where players are bunched the names spread out and a short line ties each to its dot. A dashed line marks even (rating 0). The caption gives the gap to the player above and below and the move on the last night. Everyone in the standings is on it, one-night players included, so the caption's neighbours are always the real ones. On arrival every line draws left to right together; a player who joined later starts where he joined. Needs two nights.
- Head to head (after Partners): two pickers, any two players. Record against each other, the last meeting, and their record as partners, over every night on record. Opens on you against the player you have faced most. The leader's side of the bar is lime; nothing is red.
- Clutch (took Iron man's place): best record in games decided by 2. 3 or more such games to qualify, a dot per game.
- Streak callout: a player on 5+ straight wins this season (`STREAK_MIN`) gets a small lime W6 tag under his name on the court. When that streak is ended, the phone that saved the score shows "Kevin & Tom ended Joe's 6-game streak" for 4 seconds. Wins only; losing streaks stay in Records. Not on playoff night. The night recap gets a "Win streaks" card when a streak of 5+ is still going after that night or was ended during it (with who ended it).
- Night MVP is the best +/- of the night; ties go to more wins, then fewer games. There is no minimum number of games.

## Court 2

Court 2 is the worse court. On a two-court night each game remembers its court, and who plays is decided first, so balancing never makes anyone wait. Then the eight are split into the two foursomes with court 2 in mind (`C2_W`): the players with the most court 2 games tonight land together on court 1 (counts are squared, so one player piling them up outweighs several with one each; near ties go to court 2 games this season). Fresh partners and matchups still count in that split. In simulated nights the gap between the most and fewest court 2 games is 0 with 8 players and 1 or 2 with 9, down from about 3, with partner variety unchanged. Both courts still finish before the next round is drawn.

## Sitting this game

Who's sitting is a line under the court ("Sitting this game"), not a panel beside "Up next", so it reads as now, not next. "Up next" gets the full width. Anyone sitting now who is in the next game gets a lime "up next" tag.

## Rotation

Each draw scores every possible foursome and split and picks the cheapest. Costs, highest first: games behind the leader, a repeat partner (more if they partnered in the last two rounds), an exact rematch (more if recent), sitting out twice in a row, a repeat opponent. First serve goes to whoever in the game has served first the fewest times tonight, then this season; the server is `a[1]`.

## A week off

An organizer taps "Not playing Tue …? Skip it" under the Start button on the sign-up screen. Nothing new is stored and the Firebase rules are unchanged: `tonight.date` moves to the following Tuesday (what End night already does) and the names already in are cleared. The sign-up, countdown and share message then point at the next Tuesday, with a "No pickle Tue …" note on top that carries an organizer-only Undo. `skippedDate()` works the skipped Tuesday out from `tonight.date` and the saved nights.
