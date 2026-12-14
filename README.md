# Back to the Kitchen Simulator

Somewhere, a barista is waiting for you. Today, she will wait in vain.

A first-person cooking parody in one 3D kitchen. There are twelve lessons, five ways to make coffee and absolutely no way to leave someone else the dishes.

![The kitchen and the coffee tutorial](kitchen.png)

## Play offline

[Download the game](https://github.com/AirBuddDwyer/back-to-the-kitchen-simulator/archive/refs/heads/main.zip), unzip the entire folder and open `index.html` in a WebGL 2 browser. Keep `three.min.js` and `box-art.png` next to it. No package manager, account or server required.

Press Space to start with coffee. Or pick **Easy start** for two frozen dinners with slower timers. Finish a lesson and wash up to unlock the next tool and recipe. Click a locked row to see what you need. Follow the yellow marker. Click the button to start a timed action, then stop it in the green zone. Ordinary mistakes cost four points. Serving undercooked chicken fails the dish, makes your husband sick and costs 25 points. Retry from the oven. Kitchen time is compressed. At home, use the instructions for your equipment and ingredients.

| Lesson | What you do |
| --- | --- |
| Frozen pizza · Easy | Read the box, unwrap, preheat and bake. |
| Frozen lasagna · Easy | Prepare an oven-safe tray and check the center. |
| Coffee at home | Start with a drip machine and pre-ground coffee. Earn manual methods and operate the kettle. |
| Instant ramen | Bring water to a rolling boil, stir and time the noodles. |
| Mac & cheese | Drain the pasta and bring a boxed cheese sauce together off the heat. |
| Spaghetti | Dice onion, simmer tomato sauce and toss with pasta. |
| White People Tacos | Brown ground beef, check its temperature and fill hard shells. |
| Bean chili | Bloom spices, find a gentle simmer and reduce the chili. |
| Chocolate chip cookies | Cream butter, weigh flour, portion and bake. |
| Baked ziti | Prepare pasta and sauce, build layers, bake and rest. |
| Cajun red beans and rice | Dice the trinity, brown andouille, mash beans and steam rice. |
| Chicken Parmesan | Bread and brown cutlets, then bake, probe and decide whether to serve. |

## Equipment unlocks

“Maybe your husband will buy this for you.”

Finish coffee to earn a saucepan. Ramen earns the colander, mac and cheese earns the chef’s knife, spaghetti earns the skillet, tacos earn the Dutch oven, chili earns the stand mixer, and cookies earn the baking dish. Finish baked ziti to unlock the dishwasher. On replays, go to the sink and press **G** to run a cycle.

Replay coffee as you earn new gear. Your first pot earns a French press, ramen adds a V60 and blade grinder, mac and cheese adds an AeroPress, spaghetti adds a moka pot, and tacos upgrade the grinder to burrs.

Each dish ends at the sink. Scrub every item, then rinse it and put it on the rack for your final grade. The game remembers your best scores and one active recipe in browser storage. Starting a different recipe replaces that checkpoint.

## Controls

| Input | Action |
| --- | --- |
| Click or tap | Visit a station, pick an answer or operate a tool |
| A / D and W / S, or arrow keys | Move along the counter and change your distance |
| Space, Enter or E | Visit the indicated station, start or stop a task, chop, rinse or continue |
| 1–5 | Pick the corresponding option |
| Drag in circles / side to side | Stir / scrub. Holding Space or the red button also works. |
| Mouse or A / D | Align the knife with the green line, then click or press E. After the quarter turn, crosscut into dice. |
| Backspace | Return to the kitchen view |
| R | Recipe book |
| Esc or P | Pause and access Restart dish |
| M / V | Toggle all audio / toggle narration |
| ? | Show controls from the menu or pause screen |

## Kitchen notes

The illness scene is a game penalty. At home, use a food thermometer to check that chicken reaches 165 °F and ground beef reaches 160 °F. Follow [FoodSafety.gov’s temperature chart](https://www.foodsafety.gov/food-safety-charts/safe-minimum-internal-temperatures) and [guidance on safe handling](https://www.foodsafety.gov/keep-food-safe/4-steps-to-food-safety).

## Credits

The narrator is a synthetic Werner Herzog parody. Werner Herzog did not record the lines or endorse this game. The title screen features the [revised *Cooking Simulator* box art](box-art.png).

Built with the [Omarchy Game Vibes template](OMARCHY-LICENSE.txt) and [Three.js](https://threejs.org/) r180. The bundled Three.js build is distributed under the [MIT license](THREE-LICENSE.txt). All art, captions, sounds and game logic load locally.
