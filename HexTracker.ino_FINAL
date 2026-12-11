/*
  HEX-TRACKER  —  IPI 241 Final Project (Option 1: Object Tracker)
  Ethan Berning

  A cardboard "telescope" (HC-SR04 ultrasonic sensor on an SG90 servo)
  finds and follows a Hexbug Nano wandering through a low-walled maze.

  How it works
  1. REFERENCE SCAN  (LED blue)   Sweeps the EMPTY maze once and remembers the
                                  normal distance at every angle (walls, floor
                                  clutter, the room behind).
  2. SEARCHING       (LED yellow) Sweeps across the maze. Anything noticeably CLOSER
                                  than the reference at that angle is the bug.
  3. LOCKED          (LED green)  Scans a narrow window around the bug and
                                  re-centers on it every pass. Sonar pings
                                  rise in pitch as the bug gets closer.
     LOST            (LED red)    Missed the bug several passes in a row ->
                                  back to SEARCHING.
     IGNORED                      A "target" that barely moves for ~8 s is
                                  background (a wire, a box): it gets learned
                                  into the reference and the search resumes.

  Every reading goes out over USB (115200 baud) so the Mission Control
  website can draw the radar, the bug's path, and the escape-time prediction.

  Serial lines sent:
    B,angle,cm        reference scan point
    P,angle,cm,hit    every ping (hit = 1 if it looks like the bug)
    T,millis,angle,cm position fix of the bug
    S,STATE           state change (CAL, SEARCH, LOCK, LOST, IGNORED)
  Commands it accepts (from the website or Serial Monitor):
    c = redo reference scan   m = mute/unmute buzzer   e = escape fanfare
    g<angle> = aim hint: look around this angle (sent when you click the map)
*/

#include <Servo.h>

// ---------------- Pins ----------------
const byte PIN_BUZZ  = 3;   // passive buzzer
const byte PIN_RED   = 4;   // RGB LED (common cathode, 220 ohm on each color)
const byte PIN_GREEN = 5;
const byte PIN_BLUE  = 6;
const byte PIN_TRIG  = 7;   // ultrasonic sensor
const byte PIN_ECHO  = 8;
const byte PIN_SERVO = 9;   // servo signal (orange wire)

// ---------------- Tuning ----------------
const int ANG_MIN = 46;    // sweep only covers the maze
const int ANG_MAX = 134;
const int STEP    = 2;                       // degrees per servo step
const int N_ANG   = (ANG_MAX - ANG_MIN) / STEP + 1;

const int MAX_RANGE_CM      = 95;   // ignore anything past the maze + exit runway
const int MIN_RANGE_CM      = 18;   // maze starts ~21 cm away: ignore wires/parts up close
const int DETECT_MARGIN_CM  = 6;    // must be this much closer than reference
const int TRACK_HALF_WIN    = 12;   // locked scan = lockAngle +/- this many deg
const byte LOST_LIMIT       = 4;    // missed passes before declaring LOST
const byte MIN_HITS         = 2;    // echoes needed in one pass to count as the bug
const byte STUCK_PASSES     = 15;   // a 'bug' that barely moves for this many passes is background
const int  STILL_DEG        = 6;    // 'barely moves' = stays within this many degrees...
const int  STILL_CM         = 6;    // ...and this many cm of where it was
const byte REF_PINGS        = 10;   // pings per angle in the reference scan
const int  AGREE_DEG        = 6;    // echoes only count as one object if they are
const int  AGREE_CM         = 8;    // within this many degrees and cm of each other
const unsigned long ECHO_TIMEOUT_US = 15000UL;  // ~2.5 m max echo
const int SERVO_SETTLE_MS   = 15;   // time for a 2-degree servo move

// ---------------- State ----------------
enum Mode { CALIBRATING, SEARCHING, LOCKED };
Mode mode = CALIBRATING;

Servo pan;
uint16_t reference[N_ANG];   // "normal" distance at each angle
int  currentAngle = 90;
int  sweepDir     = 1;
int  lockAngle    = 90;
int  winDir       = 1;       // locked scan alternates direction each pass
byte missCount    = 0;
int  prevHitAngle = -100;    // last search ping that looked like the bug
uint16_t prevHitCm = 0;
byte stillCount   = 0;       // passes in a row the target hasn't moved
int  stillAngle   = -1;      // where the target was when it last stopped moving
uint16_t stillCm   = 0;
uint16_t passCm[2 * 12 / 2 + 2];   // readings from the latest locked pass
bool muted        = false;

// ---------------- Helpers ----------------
int idxOf(int angle) { return (angle - ANG_MIN) / STEP; }

void setLED(bool r, bool g, bool b) {
  digitalWrite(PIN_RED, r);
  digitalWrite(PIN_GREEN, g);
  digitalWrite(PIN_BLUE, b);
}

void moveTo(int angle) {
  angle = constrain(angle, ANG_MIN, ANG_MAX);
  int jump = abs(angle - currentAngle);
  pan.write(angle);
  currentAngle = angle;
  // bigger moves need more time (SG90 ~ 2 ms per degree)
  delay(jump <= STEP ? SERVO_SETTLE_MS : SERVO_SETTLE_MS + jump * 2);
}

uint16_t pingOnce() {
  digitalWrite(PIN_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(PIN_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(PIN_TRIG, LOW);
  unsigned long us = pulseIn(PIN_ECHO, HIGH, ECHO_TIMEOUT_US);
  if (us == 0) return 999;           // no echo = "very far"
  return (uint16_t)(us / 58UL);      // microseconds -> cm
}

uint16_t pingClosestN() {
  // background = the CLOSEST echo ever seen at this angle, so flaky
  // reflections (wall edges, glancing angles) can't look like the bug later
  uint16_t best = 999;
  for (byte i = 0; i < REF_PINGS; i++) {
    uint16_t d = pingOnce();
    if (d >= MIN_RANGE_CM && d < best) best = d;
    delay(8);
  }
  return best;
}

uint16_t pingMedian3() {
  uint16_t a = pingOnce(); delay(8);
  uint16_t b = pingOnce(); delay(8);
  uint16_t c = pingOnce();
  // median of three throws out one bad echo
  if ((a <= b && b <= c) || (c <= b && b <= a)) return b;
  if ((b <= a && a <= c) || (c <= a && a <= b)) return a;
  return c;
}

bool looksLikeBug(int angle, uint16_t d) {
  if (d < MIN_RANGE_CM || d > MAX_RANGE_CM) return false;
  return (uint32_t)d + DETECT_MARGIN_CM < reference[idxOf(angle)];
}

void sendState(const char* s) {
  Serial.print(F("S,"));
  Serial.println(s);
}

void sendPing(int angle, uint16_t d, bool hit) {
  Serial.print(F("P,"));
  Serial.print(angle); Serial.print(',');
  Serial.print(d);     Serial.print(',');
  Serial.println(hit ? 1 : 0);
}

void sonarBeep(uint16_t d) {
  if (muted) return;
  // closer = higher pitch (400 Hz far -> 1600 Hz close)
  int f = map(constrain(d, 10, MAX_RANGE_CM), 10, MAX_RANGE_CM, 1600, 400);
  tone(PIN_BUZZ, f, 25);   // short, non-blocking
}

void fanfare() {
  setLED(false, true, true);
  int notes[] = {523, 659, 784, 1047};
  for (int i = 0; i < 4; i++) {
    if (!muted) tone(PIN_BUZZ, notes[i], 140);
    delay(170);
  }
  noTone(PIN_BUZZ);
}

// ---------------- Modes ----------------
void referenceScan() {
  mode = CALIBRATING;
  sendState("CAL");
  setLED(false, false, true);                 // blue
  moveTo(ANG_MIN);
  delay(400);
  for (int a = ANG_MIN; a <= ANG_MAX; a += STEP) {
    moveTo(a);
    uint16_t d = pingClosestN();
    reference[idxOf(a)] = d;
    Serial.print(F("B,")); Serial.print(a); Serial.print(','); Serial.println(d);
  }
  sweepDir = -1;                              // search starts sweeping back
  mode = SEARCHING;
  sendState("SEARCH");
}

void searchStep() {
  setLED(true, true, false);                  // yellow
  int next = currentAngle + sweepDir * STEP;
  if (next > ANG_MAX || next < ANG_MIN) { sweepDir = -sweepDir; next = currentAngle + sweepDir * STEP; }
  moveTo(next);

  uint16_t d = pingOnce();
  bool hit = looksLikeBug(currentAngle, d);
  sendPing(currentAngle, d, hit);
  if (!hit) { prevHitAngle = -100; return; }   // a run of hits must be unbroken

  // A real target gives echoes at neighbouring angles at about the same
  // distance. A lone echo with nothing next to it is clutter: skip it.
  bool neighbour = abs(currentAngle - prevHitAngle) <= AGREE_DEG &&
                   abs((int)d - (int)prevHitCm) <= AGREE_CM;
  prevHitAngle = currentAngle;
  prevHitCm = d;
  if (!neighbour) return;

  // confirm: 2 more pings here must agree on the distance
  delay(10);
  uint16_t d2 = pingOnce(); delay(10);
  uint16_t d3 = pingOnce();
  if (looksLikeBug(currentAngle, d2) && abs((int)d2 - (int)d) <= AGREE_CM &&
      looksLikeBug(currentAngle, d3) && abs((int)d3 - (int)d) <= AGREE_CM) {
    lockAngle = currentAngle;
    missCount = 0;
    stillCount = 0; stillAngle = -1;
    prevHitAngle = -100;
    mode = LOCKED;
    sendState("LOCK");
  }
}

void trackPass() {
  // scan a narrow window around the bug, alternating direction so the
  // servo never has to jump back across the window
  int start = lockAngle - winDir * TRACK_HALF_WIN;
  int stop  = lockAngle + winDir * TRACK_HALF_WIN;
  int  hitA[16];
  uint16_t hitD[16];
  int  nh = 0, n = 0;

  for (int a = start; winDir > 0 ? a <= stop : a >= stop; a += winDir * STEP) {
    if (a < ANG_MIN || a > ANG_MAX) continue;
    moveTo(a);
    uint16_t d = pingOnce();
    if (n < (int)(sizeof(passCm) / sizeof(passCm[0]))) passCm[n++] = d;
    bool hit = looksLikeBug(a, d);
    sendPing(a, d, hit);
    if (hit && nh < 16) { hitA[nh] = a; hitD[nh] = d; nh++; }
  }

  // Keep only the biggest group of echoes that agree with each other
  // (close in angle AND distance). Scattered clutter never forms a group.
  int best = -1, bestCount = 0;
  for (int i = 0; i < nh; i++) {
    int c = 0;
    for (int j = 0; j < nh; j++)
      if (abs(hitA[i] - hitA[j]) <= AGREE_DEG && abs((int)hitD[i] - (int)hitD[j]) <= AGREE_CM) c++;
    if (c > bestCount) { bestCount = c; best = i; }
  }
  long angleSum = 0;
  int  hits = 0;
  uint16_t nearest = 999;
  if (best >= 0) {
    for (int j = 0; j < nh; j++)
      if (abs(hitA[best] - hitA[j]) <= AGREE_DEG && abs((int)hitD[best] - (int)hitD[j]) <= AGREE_CM) {
        angleSum += hitA[j]; hits++;
        if (hitD[j] < nearest) nearest = hitD[j];
      }
  }
  int passStart = start, passDir = winDir;
  winDir = -winDir;

  if (hits >= MIN_HITS) {
    lockAngle = (int)(angleSum / hits);       // center of the echo
    lockAngle = constrain(lockAngle, ANG_MIN, ANG_MAX);
    missCount = 0;
    setLED(false, true, false);               // green
    Serial.print(F("T,"));
    Serial.print(millis());   Serial.print(',');
    Serial.print(lockAngle);  Serial.print(',');
    Serial.println(nearest);
    sonarBeep(nearest);

    // A real Hexbug never sits perfectly still for long. If the "target"
    // hasn't moved at all for STUCK_PASSES passes, it's part of the
    // background: learn it into the reference and go back to searching.
    if (stillAngle >= 0 && abs(lockAngle - stillAngle) <= STILL_DEG &&
        abs((int)nearest - (int)stillCm) <= STILL_CM) {
      if (++stillCount >= STUCK_PASSES) {
        int i = 0;
        for (int a = passStart; passDir > 0 ? a <= passStart + 2 * TRACK_HALF_WIN : a >= passStart - 2 * TRACK_HALF_WIN; a += passDir * STEP) {
          if (a < ANG_MIN || a > ANG_MAX) continue;
          // learn this spot as background: a missed (flaky) echo counts as the
          // target's distance, so the same clutter can't re-trigger next sweep
          uint16_t learn = (i < n && passCm[i] < 999) ? passCm[i] : nearest;
          if (learn < reference[idxOf(a)]) reference[idxOf(a)] = learn;
          i++;
        }
        stillCount = 0; stillAngle = -1;
        sendState("IGNORED");
        mode = SEARCHING;
        sendState("SEARCH");
        return;
      }
    } else {
      stillCount = 0;                         // it moved: new anchor point
      stillAngle = lockAngle;
      stillCm = nearest;
    }
  } else if (++missCount >= LOST_LIMIT) {
    setLED(true, false, false);               // red
    sendState("LOST");
    if (!muted) tone(PIN_BUZZ, 200, 200);
    stillCount = 0; stillAngle = -1;
    prevHitAngle = -100;
    mode = SEARCHING;
    sendState("SEARCH");
  }
}

void handleCommands() {
  while (Serial.available()) {
    char c = Serial.read();
    if (c == 'c') referenceScan();
    else if (c == 'm') { muted = !muted; noTone(PIN_BUZZ); }
    else if (c == 'e') fanfare();
    else if (c == 'g') {                      // aim hint from the website: g<angle>
      int a = Serial.parseInt();
      if (a >= ANG_MIN - 30 && a <= ANG_MAX + 30) {
        lockAngle = constrain(a, ANG_MIN, ANG_MAX);
        moveTo(lockAngle);
        missCount = 0; stillCount = 0; stillAngle = -1; prevHitAngle = -100;
        mode = LOCKED;                          // scan a window around the hint
        sendState("AIM");
      }
    }
  }
}

// ---------------- Main ----------------
void setup() {
  Serial.begin(115200);
  Serial.setTimeout(50);                      // fast parsing of aim hints
  pinMode(PIN_TRIG, OUTPUT);
  pinMode(PIN_ECHO, INPUT);
  pinMode(PIN_RED, OUTPUT);
  pinMode(PIN_GREEN, OUTPUT);
  pinMode(PIN_BLUE, OUTPUT);
  pan.attach(PIN_SERVO);
  pan.write(90);
  currentAngle = 90;

  Serial.println(F("HEX-TRACKER READY. Keep the bug OUT of the maze: reference scan in 3 s..."));
  for (int i = 0; i < 3; i++) {             // blink blue while waiting
    setLED(false, false, true); delay(500);
    setLED(false, false, false); delay(500);
  }
  referenceScan();
}

void loop() {
  handleCommands();
  if (mode == SEARCHING) searchStep();
  else if (mode == LOCKED) trackPass();
}
