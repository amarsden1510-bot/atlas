ATLAS for the rabbit r1: stage one
==================================

A pocket explorer: a globe with rivers, mountains and seas, a card of facts for each of
195 countries, world top tens and geography challenges.
It runs entirely from the files in this folder. No AI, no rabbit assistant, and nothing
is sent anywhere once it has loaded.


WHAT IS IN THIS FOLDER

  index.html      the creation itself: the look and all the code
  atlas-data.js   countries, flags and map shapes
  atlas-facts.js  the facts on each country card, in plain text, easy to edit
  install.html    shows the QR code that the r1 scans
  icon.png        the icon shown on the r1
  LICENCES.txt    credits for the data, flags and typeface


1. PUT IT ON THE WEB

The r1 installs a creation from an https address, so the folder needs to be hosted.
Both of these are free.

GitHub Pages
  1. On github.com make a new public repository, for example "atlas".
  2. Choose Add file > Upload files, drag in everything from this folder, and commit.
  3. Go to Settings > Pages. Under "Build and deployment" set the source to
     "Deploy from a branch", the branch to "main" and the folder to "/ (root)". Save.
  4. After a minute or two the site is live at https://YOUR-NAME.github.io/atlas/

Netlify
  Drag this folder onto app.netlify.com/drop, then sign in so the site is kept.

The site is public to anyone who has the address. Nothing in it is personal.


2. INSTALL IT ON THE r1

  1. On a phone or computer, open https://YOUR-NAME.github.io/atlas/install.html
  2. On the r1, open the creations card and choose "add via QR code". Scan the code.
  3. Open ATLAS from the creations list.


3. USING IT

  Wheel         Move up and down lists, turn the pages of a card, zoom the globe.
                Zoom in and rivers, lakes, peaks and the names of seas, mountain
                ranges and deserts appear.
  Side button   Choose. On the globe it opens the country under the ring.
  Going back    Scroll up past the top until the arrow in the corner turns orange,
                then press the button. Tapping the arrow works too.
  Touch         Tap rows and answers, drag the globe, swipe cards up and down.

Find the city (in Challenges): you are given a city. Drag or tap the globe and zoom
with the wheel until the ring sits where you think the city is, then press the button
(or tap Drop pin). A guess within 50 km scores 100 points and the score falls away
with distance. Five cities make a round. Levels 1 and 2 name the countries on the
globe; level 3 hides them, uses lesser-known cities and is stricter on distance.

Playing again and high scores: every round is drawn at random and leaves out what the
last few rounds asked, so the challenges can be played as often as you like. The top
five scores at each level of every challenge are kept, with the day they were set.
See them from High scores at the bottom of Challenges, or from High scores on any
challenge's first screen. The results screen says when a round sets a new high score.

Open index.html on a phone or computer and you get a preview, with on-screen
buttons standing in for the wheel and the side button.


4. CHANGING THINGS

  A fact is wrong       Edit it in atlas-facts.js. Each country has its own entry.
  A different home      Near the top of the script in index.html, change HOME and
                        HOME_SHORT. Every size comparison uses it.
  Round length          QUIZ_LENGTH in the same place.
  Find the city         PIN_ROUND (cities in a round), PIN_SCALE (how quickly points
                        fall away, per level) and PIN_BULLSEYE, where that game starts
                        in the script.
  High scores           HI_KEEP (scores kept at each level) and RECENT_KEEP (how much
                        of the last rounds a new round leaves out), near the top of
                        the challenges part of the script.
  Screens stutter       Set FX to false in the same place to turn off the slide.
  Wheel feels backwards Set WHEEL_FLIP to true in the same place.

After any change: upload the changed files, open install.html, raise the version by
one and scan again. The r1 keeps a copy of what it installed and will not notice a
change otherwise. If the old ATLAS is still listed on the r1, remove it.

Updating from an earlier ATLAS folder: upload everything in this folder over the old
files (on GitHub: Add file > Upload files, drag it all in, commit). Then open
install.html again. A newer folder raises the version by itself, so just scan the
new code. About ATLAS, at the bottom of the Passport, shows which version is running.


5. GOOD TO KNOW

  - This has been tested in Chrome at the r1's screen size (240 x 282), with stand-ins
    for the r1's wheel, button and storage. It has not been run on an r1 itself, so
    expect to find something to adjust the first time.
  - Explored countries, levels and high scores are saved on the device, and Start again
    in the Passport clears them. Whether the r1 keeps them when a newer ATLAS is
    installed over an older one has not been checked on a device.
  - "195 countries" means the 193 members of the United Nations plus Vatican City and
    Palestine. Other places, such as Greenland or Taiwan, are named on the globe but
    have no card.
  - Populations are World Bank figures for 2025, rounded. Mountains, coasts, rivers,
    cities, flag meanings and name origins come from the World Factbook, 2026 edition.
    Flag meanings say what the colours stand for, which is sometimes "blood shed for
    independence". Nothing stronger than that is in the text.
  - River lengths are only given for the world's long rivers, and for the UK's.
  - Find the city has 373 cities: 186 capitals, and 187 other big or well-known
    cities, with extra ones for the UK. Their positions come from Natural Earth.
  - Not in stage one: "Ask anything" and voice.
