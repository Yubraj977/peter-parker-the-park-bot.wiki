<table><tr><td width="100%" align="center">

<br>

<kbd>CSC 434 · FINAL PROJECT</kbd>

<br>

<h1 align="center">🅿️ Peter Parker the ParkBot</h1>

<h2 align="center">A camera that sees free parking spots,<br>and a chatbot that tells you where to park</h2>

<br>

<h3 align="center">Yubraj · Bibek Shah · <i>(add names)</i></h3>

<br>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>01 / 10</kbd>

<h1>The Problem</h1>

<h3>🚗🔁&nbsp; Drivers circle a full lot looking for a free spot</h3>
<h3>⛽&nbsp; They waste time and fuel, and add traffic</h3>
<h3>🤐&nbsp; The lot <i>knows</i> which spots are free. It just can't <b>tell</b> anyone.</h3>

<br>

<h2 align="center">💡 Our idea</h2>
<h3 align="center">Point a camera at the lot, let AI work out which spots are free,<br>and let people simply ask: <i>"Where can I park?"</i></h3>

<br>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>02 / 10</kbd>

<h1>Our Demo Lot</h1>

<h3>A whiteboard parking lot, toy cars, and a camera on a tripod looking straight down.</h3>

<div align="center">

```
┌──────┬──────┬──────┬──────┬──────┐
│  A1  │  A2  │  A3  │  A4  │  A5  │   Lot A
└──────┴──────┴──────┴──────┴──────┘
             driving aisle
┌──────┬──────┬──────┬──────┬──────┐
│  B1  │  B2  │  B3  │  B4  │  B5  │   Lot B
└──────┴──────┴──────┴──────┴──────┘
```

</div>

<h3 align="center">10 spots · 2 lots · 1 camera</h3>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>03 / 10</kbd>

<h1>How It Works</h1>

<table>
<tr><th>Step</th><th>What happens</th><th>Code</th></tr>
<tr><td><h3>📷 See</h3></td><td><h3>Take a photo of the lot every 5 seconds</h3></td><td><sub><code>main.py</code></sub></td></tr>
<tr><td><h3>✂️ Cut</h3></td><td><h3>Cut the photo into 10 spot pictures</h3></td><td><sub><code>spots.py</code></sub></td></tr>
<tr><td><h3>🧠 Decide</h3></td><td><h3>A neural network labels each spot empty or taken</h3></td><td><sub><code>cnn_tabletop.keras</code></sub></td></tr>
<tr><td><h3>📄 Share</h3></td><td><h3>Save the result to status.json</h3></td><td><sub><code>main.py</code></sub></td></tr>
<tr><td><h3>💬 Answer</h3></td><td><h3>A chatbot reads it and answers in plain English</h3></td><td><sub><code>mcp/server.py</code></sub></td></tr>
</table>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>04 / 10</kbd>

<h1>The Brain: a CNN</h1>

<h3>A Convolutional Neural Network looks at one spot at a time (shrunk to 64×64 pixels) and answers <b>empty</b> or <b>taken</b>.</h3>

<div align="center">

```
spot picture → [Conv] → [Pool] → [Conv] → [Pool] → [Dense] → empty / taken
```

</div>

<h3>First training: <b>CNRPark-EXT</b>, about 150,000 photos of real parking spots from security cameras, in sun ☀️, rain 🌧️ and cloud ☁️.</h3>

<br>

<h1 align="center">✅ 98.45% accurate</h1>
<h3 align="center">on real parking-lot photos</h3>
<p align="center"><sub>tested on 2,000 photos it had never seen</sub></p>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>05 / 10</kbd>

<h1>Then It Failed on Our Table 😬</h1>

<h3>We pointed it at our toy lot and it said <b>every spot was empty</b>, even with 3 toys on the board.</h3>

<h3>Why? It had only ever seen real cars, from a security camera at an angle. Toy cars on a whiteboard, seen from straight above, looked like nothing it knew.</h3>

<br>

<h1 align="center">98% accurate → 0 cars found</h1>
<h3 align="center">Great on its own data. Blind in a new place.</h3>

<br>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>06 / 10</kbd>

<h1>The Fix: Transfer Learning</h1>

<h3>We didn't start over. We taught the existing model about our table:</h3>

<h3>📸&nbsp; Took 11 photos of the table, moving the cars around each time</h3>
<h3>🏷️&nbsp; Labelled which spots were taken in each photo</h3>
<h3>🔁&nbsp; Kept training the old model on those 110 spot pictures, with random flips, lighting changes and shifts</h3>

<table>
<tr><th>Model</th><th>Cars found on photos it never trained on</th></tr>
<tr><td><h3>Original (real lots only)</h3></td><td><h2>0 of 2 ❌</h2></td></tr>
<tr><td><h3>Fine-tuned on our table</h3></td><td><h2>2 of 2 ✅</h2></td></tr>
</table>

<h2 align="center">100 / 100 hidden spots correct</h2>
<p align="center"><sub>Retrained 5 times, hiding a different pair of photos each time</sub></p>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>07 / 10</kbd>

<h1>Talking to the Lot: the Chatbot</h1>

<h3>The MCP server gives Claude three tools that read the live data:</h3>

<table>
<tr><th>Tool</th><th>Answers</th></tr>
<tr><td><code>get_occupancy(lot)</code></td><td><h3>How many spots are free / taken in a lot</h3></td></tr>
<tr><td><code>free_spots(lot)</code></td><td><h3>Which exact spots are free</h3></td></tr>
<tr><td><code>best_lot()</code></td><td><h3>Which lot has the most space</h3></td></tr>
</table>

<h3>With A3, A4 and A5 taken:</h3>

<table>
<tr><th>You ask</th><th>ParkBot answers</th></tr>
<tr><td><h3>Where can I park?</h3></td><td><h3>Go to Lot B: 5 of 5 spots free.</h3></td></tr>
<tr><td><h3>Is A3 free?</h3></td><td><h3>A3 is taken.</h3></td></tr>
<tr><td><h3>Is Lot A full?</h3></td><td><h3>No, Lot A has 2 of 5 spots free.</h3></td></tr>
<tr><td><h3>Which spots are free in Lot A?</h3></td><td><h3>Free spots in Lot A: A1, A2.</h3></td></tr>
<tr><td><h3>How many spots are free in total?</h3></td><td><h3>7 of 10 spots are free in total.</h3></td></tr>
</table>

<p>⚠️ If the camera stops, the bot warns that the data may be out of date.<br>
🆚 We also built a rule-based bot (plain if/else, no AI) and tested both on 50 questions to compare them.</p>

</td></tr></table>

<br>

<table><tr><td width="100%" align="center">

<kbd>08 / 10</kbd>

<h1>🎬 Live Demo</h1>

<br>

<h2>1&nbsp;·&nbsp; Start the camera: <code>python main.py</code></h2>
<h2>2&nbsp;·&nbsp; Move a car 🚗 into a spot</h2>
<h2>3&nbsp;·&nbsp; Within 5 seconds the spot turns red in <code>lot_view.jpg</code></h2>
<h2>4&nbsp;·&nbsp; Ask ParkBot <i>"Where can I park?"</i> and the answer changes</h2>

<br>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>09 / 10</kbd>

<h1>What We Learned</h1>

<h3>🎯&nbsp; <b>High accuracy doesn't travel.</b> 98% on one dataset meant 0% on ours.</h3>
<h3>🔁&nbsp; <b>Transfer learning is powerful.</b> About 10 labelled photos fixed it, with no retraining from scratch.</h3>
<h3>🧩&nbsp; <b>Connecting the parts was half the work:</b> camera → crops → model → file → chatbot.</h3>
<h3>🤖&nbsp; <b>LLMs + tools:</b> MCP lets a chatbot answer from live data instead of guessing.</h3>

</td></tr></table>

<br>

<table><tr><td width="100%">

<kbd>10 / 10</kbd>

<h1>Limits &amp; Next Steps</h1>

<table>
<tr><th>Limit today</th><th>Next step</th></tr>
<tr><td><h3>Camera must not move (spots are fixed boxes)</h3></td><td><h3>Find spot lines automatically</h3></td></tr>
<tr><td><h3>Trained mostly on one toy car</h3></td><td><h3>More cars, more photos</h3></td></tr>
<tr><td><h3>One room, one light</h3></td><td><h3>Photos at different times of day</h3></td></tr>
<tr><td><h3>One small lot</h3></td><td><h3>Multiple cameras for a real lot</h3></td></tr>
</table>

</td></tr></table>

<br>

<table><tr><td width="100%" align="center">

<br><br>

<h1 align="center">Thank You! 🙏</h1>

<h2 align="center">Questions?</h2>

<br>

<p align="center"><sub>🅿️ Peter Parker the ParkBot · CSC 434</sub></p>

<br>

</td></tr></table>

<br>

<details>
<summary><b>Appendix: how to run it</b></summary>

### Setup (once)

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Run

```bash
python main.py                          # live camera, every 5 seconds
python main.py tabletop/photo_01.jpg    # or test on a saved photo
cd mcp && python rule_bot.py            # chat with the rule-based bot
```

To use Claude, connect the MCP server to Claude Desktop: see `mcp/README.md` in the repo.

### Retrain the model

1. `python capture.py`: press Enter for each photo, moving the toys between shots
2. Add a line per photo to `tabletop/labels.csv` listing the taken spots, e.g. `photo_12.jpg,A2 B4`
3. `python finetune.py`: prints before/after accuracy and saves `cnn_tabletop.keras`

If the camera moved, re-measure the spot boxes in `spots.py` first.

</details>
