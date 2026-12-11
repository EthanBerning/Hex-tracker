# HEX-TRACKER — Build Guide

An Arduino "telescope" that follows a Hexbug through a maze, with a live Mission Control website that predicts when the bug will escape.
IPI 241 Final Project, Option 1: Object Tracker. Ethan Berning.

**Files**
- `HexTracker/HexTracker.ino`: the Arduino code
- `index.html`: the Mission Control website
- `README.md`: this guide

---

## 1. Parts (all from the ELEGOO kit, plus the Hexbug)

| Qty | Part | Job |
|---|---|---|
| 1 | ELEGOO UNO R3 + USB cable | The brain |
| 1 | Ultrasonic sensor (HC-SR04) | The telescope's "eye" |
| 1 | Servo motor SG90 | Turns the telescope (0–180°) |
| 1 | RGB LED | Status light |
| 3 | 220 Ω resistors (red-red-brown) | One per LED color |
| 1 | Passive buzzer (the one **without** the sticker, circuit board visible underneath) | Sonar pings |
| 1 | 830 breadboard + jumper wires | Wiring |
| 1 | Hexbug Nano | The "planet" |
| – | Cardboard, tape/hot glue, an index card | Telescope stand, maze, bug's flag |

Your Mac only has USB-C ports, so you'll need a USB-C to USB-B cable, or a USB-C adapter for the kit's cable.

## 2. Wiring

First, run two jumpers from the Arduino to the breadboard: **5V → red (+) rail** and **GND → blue (–) rail**.

| From | To |
|---|---|
| Ultrasonic **VCC** | + rail |
| Ultrasonic **Trig** | pin **7** |
| Ultrasonic **Echo** | pin **8** |
| Ultrasonic **GND** | – rail |
| Servo **red** wire | + rail |
| Servo **brown** wire | – rail |
| Servo **orange** wire | pin **9** |
| RGB LED **longest leg** | – rail |
| RGB LED **red** leg (outside, next to longest) → 220 Ω | pin **4** |
| RGB LED **green** leg → 220 Ω | pin **5** |
| RGB LED **blue** leg (other outside leg) → 220 Ω | pin **6** |
| Buzzer **+** (longer leg) | pin **3** |
| Buzzer **–** | – rail |

If the LED shows the wrong colors, the green and blue legs are swapped. Swap those two wires.

**If the servo twitches or the Arduino keeps restarting**, the servo is pulling too much power from USB. Plug the kit's **power supply module** onto the breadboard, power it with the 9V adapter, set its jumper to **5V**, and feed the servo from that rail. Keep a wire between the module's GND and the Arduino's GND.

## 3. Upload the code

1. Open `HexTracker/HexTracker.ino` in the Arduino IDE.
2. **Tools → Board → Arduino Uno**. **Tools → Port →** the one that says `usbserial` or `usbmodem`.
   - If no port shows up, the board probably has a CH340 USB chip that needs a driver. Search "CH340 driver Mac".
3. Click **Upload** (the → arrow).
4. Open **Serial Monitor** and set it to **115200 baud**. You should see:
   - `HEX-TRACKER READY…`, then the LED blinks blue for 3 seconds.
   - Many `B,angle,distance` lines as it sweeps. This is the **reference scan**, so keep your hands and the bug out of the way.
   - `S,SEARCH`, and the LED turns yellow while it sweeps back and forth.
5. Hold your hand about 40 cm in front. You should see `S,LOCK`, a green LED, beeps and `T,…` lines. Move your hand slowly and the telescope should follow.

**Close Serial Monitor before using the website.** Only one program can use the USB port at a time.

## 4. Physical build

**Telescope** (final version, see Drawing 2 in the report)
- Fold a 5 × 8 cm cardboard strip into an L. Hot-glue the 3 cm foot flat on the servo's cross arm so the backplate stands up facing the maze, brace it with a cardboard triangle, and wrap it with tape.
- Tape the sensor to the backplate **upside down (pins on top)**, eyes facing the maze. Leave the two silver "eyes" open and flush at the front.
- Glue a stiff cardboard platform on an **upside-down bowl** (about 5 cm tall) and glue the servo on it.
- Set the bowl on an upside-down paper plate with a **pencil under its front edge** so the platform tilts **10° up**.
- Result: eyes **11 cm above the board**, beam tilted 10° up, **21.5 cm** from the near wall, centered.
- Why: the sensor hears only the *first* echo inside a cone about ±15° wide. Lower or level, the near wall and then the floor sat inside the cone and hid the bug.

**Maze** (matches the default map on the website)
- 4 × 4 grid of **15 cm cells**, 60 × 60 cm total, on a smooth floor or table.
- Walls are jumbo craft sticks (5.86 × 0.7 in) hot-glued on edge, **1.8 cm tall**, on two taped-together black foam boards. 23 sticks.
- The maze's near edge is **21.5 cm** in front of the telescope's eyes, centered left to right. Set the same gap in the website's Maze setup.
- Build it like the drawing in the website's "Maze setup" panel, with the top of the drawing farthest from the telescope. You can design your own maze and redraw it there. That's a good creativity point.

**Hexbug flag**
- Roll paper into a tube about **3.5 cm wide and 10 cm tall** and tape it shut.
- Tape it upright on the Hexbug's back.
- A round tube reflects sound back toward the sensor from every direction, which a flat card doesn't.
- If the bug keeps flipping over, make the tube shorter.

## 5. Mission Control website

**Put it online (GitHub Pages)**
1. Go to github.com → **New repository**. Name it `Hex-tracker`, make it **Public**, and click **Create**.
2. Click **Add file → Upload files**, drag in `index.html`, `README.md` and `HexTracker.ino`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and click **Save**.
4. About a minute later the site is live at `https://YOUR-USERNAME.github.io/hex-tracker/`.

**Use it** (Chrome or Edge only, because Safari can't talk to USB devices)
1. Plug in the Arduino and open the site.
2. Click **Connect telescope** and pick the Arduino's port. This restarts the Arduino, so **keep the bug out of the maze** until the light turns yellow.
3. Put the bug in **D2** (the final telescope reliably sees rows C and D plus B2), switch it on, and click **Start run**.
4. If the telescope loses the bug, **click where the bug is on the map**. The telescope turns there and tracks from that spot (logged as "Aim hint").
5. The site detects the escape automatically once the bug is clearly outside the maze. If tracking drops it right at the exit, click **Mark escaped**.
6. After 3 to 5 runs, click **Fit k from runs** to calibrate the model. Then do a few more runs to show the prediction improving.
7. Click **Export CSV** to save the data for your graphs.

**Simulate** runs a fake telescope and fake bug, so you can try the site without hardware.

## 6. The prediction model

1. Each position fix (angle + distance) is converted to x/y coordinates and placed in a maze cell.
2. The site knows the shortest path from every cell to the exit (breadth-first search), so it computes **path remaining = (cells to exit + ½) × cell size**.
3. **Speed** is the distance actually traveled over the last 8 seconds, ignoring sensor jitter under 0.8 cm.
4. **ETA = k × path remaining ÷ speed.**
   - With **k = 1**, the model assumes the bug drives straight to the exit. It won't, because Hexbugs wander randomly.
   - **k**, the "wander factor," is fitted from real runs: for every prediction, actual time left ÷ raw prediction, using the median per run and then the average across runs.
5. **Next position:** the current velocity is projected 1 second ahead (the hollow circle on the map).
6. **Speed and direction changes:** a turn of more than 50°, or a speed change of more than 50% between 3-second windows, is written to the Mission Log.

## 7. Tuning (top of the .ino file)

| If… | Change |
|---|---|
| It locks onto walls or empty space | Raise `DETECT_MARGIN_CM` (6 → 8 or 10) |
| It never notices the bug | Lower `DETECT_MARGIN_CM` (6 → 4); make the flag bigger |
| It keeps losing a fast-moving bug | Raise `TRACK_HALF_WIN` (12 → 16) |
| It loses the bug after short gaps | Raise `LOST_LIMIT` (4 → 6) |
| The website's map is mirrored (bug moves left, dot moves right) | Tick **Mirror servo direction** in Maze setup |

After any change, upload again. Press **Re-scan maze** whenever you move the telescope or the maze.
