# Chrome Dino — Complete Editable Game Data Reference

Every value below is taken directly from the official Chromium TypeScript source
in `dino_game/`. Path prefixes: `dino_game/` unless stated otherwise. The
community JS port mirrors these values in
`standalone_js_reference/resources/dino_game/`.

---

## 1. World & engine (`constants.ts`, `offline.ts`)

| Setting | Value | Where |
|---|---|---|
| Canvas logical size | `600 × 150` px | `constants.ts` → `DEFAULT_DIMENSIONS` |
| Frame rate | `60` FPS (`msPerFrame = 1000 / 60 ≈ 16.667` ms) | `constants.ts` → `FPS` |
| HiDPI detection | `window.devicePixelRatio > 1` → uses 2× sprites & 2× source rects | `constants.ts` → `IS_HIDPI` |
| Mobile detection | `/Android/` or `/CriOS/` | `constants.ts` → `IS_MOBILE`, `IS_IOS` |
| RTL detection | `document.documentElement.dir === 'rtl'` (mirrors score & flips canvas) | `constants.ts` → `IS_RTL` |
| Canvas background fill | `#f7f7f7` | `offline.ts` → `init()` |
| Ground Y of T-Rex | `150 - 47 - 10 = 93` | `trex.ts` → constructor |
| Intro animation | `0.4s ease-out` container expansion, dino slides from x=0 to x=50 over 1500 ms | `offline.ts` `playIntro()`, `trex.ts` `introDuration` |
| Arcade mode URL | `chrome://dino/`; canvas scaled to fit window, top offset 10% | `offline.ts` → `ARCADE_MODE_URL`, `setArcadeModeContainerScale()` |

---

## 2. Runner configs (`offline.ts` lines 36–81, `game_config.ts`)

### `defaultBaseConfig` (shared by all modes)

| Key | Value | Meaning |
|---|---|---|
| `audiocueProximityThreshold` | `190` | px distance for jump audio cue |
| `audiocueProximityThresholdMobileA11y` | `250` | mobile a11y cue threshold |
| `bgCloudSpeed` | `0.2` | cloud scroll factor |
| `bottomPad` | `10` | padding below dino feet |
| `canvasInViewOffset` | `-10` | scroll threshold before input activates |
| `clearTime` | `3000` ms | warm-up before obstacles appear (`×1.2` with audio cues) |
| `cloudFrequency` | `0.5` | chance to spawn a new cloud |
| `fadeDuration` | `1` s | fade when switching alt-game sprites |
| `flashDuration` | `1000` ms | alt-game swap flash |
| `gameoverClearTime` | `1200` ms | lockout before jump key can restart |
| `initialJumpVelocity` | `12` | debug/base jump speed setting |
| `invertFadeDuration` | `12000` ms | max duration of night-mode invert |
| `maxBlinkCount` | `3` | idle blinks before loop stops |
| `maxClouds` | `6` | max simultaneous clouds |
| `maxObstacleLength` | `3` | max cacti in a cluster |
| `maxObstacleDuplication` | `2` | max identical obstacles in a row |
| `resourceTemplateId` | `'audio-resources'` | HTML template with base64 MP3s |
| `speed` | `6` | base starting speed |
| `speedDropCoefficient` | `3` | fast-fall multiplier |
| `arcadeModeInitialTopPosition` | `35` | arcade vertical offset |
| `arcadeModeTopPositionPercent` | `0.1` | 10% of available height |

### `normalModeConfig` vs `slowModeConfig` (accessibility slow speed)

| Key | Normal | Slow |
|---|---|---|
| `speed` (start) | `6` | `4.2` |
| `maxSpeed` | `13` | `9` |
| `acceleration` (per frame) | `0.001` | `0.0005` |
| `gapCoefficient` | `0.6` | `0.3` (doubled in obstacle constructor → effectively 0.6) |
| `invertDistance` (display pts) | `700` | `350` |
| `mobileSpeedCoefficient` | `1.2` | `1.5` |
| `audiocueProximityThreshold` | `190` | `170` |
| `audiocueProximityThresholdMobileA11y` | `250` | `220` |

Speed formula (`offline.ts` `update()` & `setSpeed()`):
```
distanceRan += currentSpeed * deltaTime / msPerFrame          // in px
if (currentSpeed < maxSpeed) currentSpeed += acceleration     // per frame
if (canvasWidth < 600 && !slowdown):
    mobileSpeed = currentSpeed * canvasWidth / 600 * mobileSpeedCoefficient
    currentSpeed = min(currentSpeed, mobileSpeed)
```
Horizontal obstacle movement: `xPos -= Math.floor((speed * FPS / 1000) * deltaTime)`.

---

## 3. T-Rex player (`trex.ts`)

### `defaultTrexConfig`

| Key | Value | Meaning |
|---|---|---|
| `width` | `44` | standing width (px) |
| `height` | `47` | standing height (px) |
| `widthDuck` | `59` | ducking width (px) |
| `heightDuck` | `25` | ducking height (px) |
| `spriteWidth` | `262` | full dino row width in 1× sprite sheet |
| `startXPos` | `50` | resting X on canvas |
| `dropVelocity` | `-5` | max downward velocity when jump released |
| `speedDropCoefficient` | `3` | fast-fall multiplier |
| `introDuration` | `1500` ms | slide-in duration |
| `flashOn` / `flashOff` | `100` / `175` ms | alternate-game flash alpha timing |
| `invertJump` | `false` | used only by alt game modes |

### Jump presets

| Preset | `gravity` | `maxJumpHeight` | `minJumpHeight` | `initialJumpVelocity` |
|---|---|---|---|---|
| `normalJumpConfig` | `0.6` | `30` | `30` | `-10` |
| `slowJumpConfig` (a11y slow) | `0.25` | `50` | `45` | `-20` |

Jump physics (per 1/60 s animation step, `framesElapsed = deltaTime / (1000/60)`):
```
startJump(speed):  jumpVelocity = initialJumpVelocity - (speed / 10)
updateJump():      yPos += jumpVelocity * framesElapsed   (× speedDropCoefficient if speedDrop)
                   jumpVelocity += gravity * framesElapsed
reachedMinHeight:  yPos < groundYPos - minJumpHeight
endJump():         if reachedMinHeight && jumpVelocity < dropVelocity → jumpVelocity = dropVelocity
setSpeedDrop():    jumpVelocity = 1; yPos += jumpVelocity * 3 * framesElapsed
```
So at base speed 6, initial upward velocity is `-10 - 0.6 = -10.6` px/frame.

### Animation frames (1× source X offsets inside `tRex` sprite position)

| Status | Frames (`sourceX`) | ms/frame | FPS |
|---|---|---|---|
| `WAITING` | `[44, 0]` | `1000/3` | 3 (also blinks) |
| `RUNNING` | `[88, 132]` | `1000/12` | 12 |
| `CRASHED` | `[220]` | `1000/60` | 60 |
| `JUMPING` | `[0]` | `1000/60` | 60 |
| `DUCKING` | `[264, 323]` | `1000/8` | 8 |

Blink: random `0..BLINK_TIMING` = `0..7000` ms.

### T-Rex collision boxes (relative to dino's top-left, `trex.ts` lines 96–106)

Running (6 boxes):
```
(22,  0, 17, 16)   head
( 1, 18, 30,  9)   torso top
(10, 35, 14,  8)   foot
( 1, 24, 29,  5)
( 5, 30, 21,  4)
( 9, 34, 15,  4)
```
Ducking (1 box):
```
(1, 18, 55, 25)
```
Collision detection (`offline.ts` `checkForCollision`):
1. Outer box `tRexBox = (xPos+1, yPos+1, width-2, height-2)` (1 px white border trim).
2. Outer box `obstacleBox = (xPos+1, yPos+1, width*size-2, height-2)`.
3. AABB broad-phase check (`boxCompare`).
4. For each adjusted child box, AABB check; first intersection = crash.

---

## 4. Obstacles (`offline_sprite_definitions.ts` lines 142–203, `obstacle.ts`)

`maxGapCoefficient = 1.5`, `maxObstacleLength = 3`, `obstacle.size = randomInt(1, 3)`
(forced to 1 if `size > 1` and `speed < multipleSpeed`).

| Type | Size (w×h) | `yPos` (desktop / mobile) | `multipleSpeed` | `minGap` | `minSpeed` | Frames | `speedOffset` | Collision boxes `[x,y,w,h]` |
|---|---|---|---|---|---|---|---|---|
| `cactusSmall` | `17 × 35` | `105` | `4` | `120` | `0` | — | — | `(0,7,5,27) (4,0,6,34) (10,4,7,14)` |
| `cactusLarge` | `25 × 50` | `90` | `7` | `120` | `0` | — | — | `(0,12,7,38) (8,0,7,49) (13,10,10,38)` |
| `pterodactyl` | `46 × 40` | `[100,75,50]` / `[100,50]` | `999` | `150` | `8.5` | `2` @ `1000/6` ms | `±0.8` | `(15,15,16,5) (18,21,24,6) (2,14,4,3) (6,10,4,7) (10,8,6,9)` |
| `collectable` (alt mode only) | `31 × 24` | `104` | `1000` | `9999` | `0` | — | — | `(0,0,32,25)` |

Cluster width: `width = type.width * size`. For `size > 1`, middle collision box is
stretched to `width - box[0].width - box[2].width`, and `box[2].x = width - box[2].width`.

Gap formula (`Obstacle.getGap`):
```
minGap = round(width * speed + typeConfig.minGap * gapCoefficient)
maxGap = round(minGap * maxGapCoefficient)   // 1.5
gap    = randomInt(minGap, maxGap)
if (hasAudioCues) gap *= 2
```
Slow mode (`Horizon.adjustObstacleSpeed`): `multipleSpeed /= 2`, `minGap *= 1.5`,
`minSpeed /= 2`, variable `yPos` collapses to first value.

Spawning (`Horizon`): first obstacle after `clearTime` (3000 ms); next obstacle is
created once `lastObstacle.xPos + lastObstacle.width + lastObstacle.gap < canvasWidth`;
`maxObstacleDuplication = 2` prevents >2 identical consecutive types.

---

## 5. Sprite sheet coordinates (`offline_sprite_definitions.ts` lines 102–137)

Both sheets are PNGs with all art on one image. `ldpi` = `100-offline-sprite.png`,
`hdpi` = `200-offline-sprite.png` (source rects are multiplied ×2 automatically).

| Sprite | 1× `{x, y}` | 2× `{x, y}` |
|---|---|---|
| `tRex` | `{848, 2}` | `{1678, 2}` |
| `cactusSmall` / `obstacle` | `{228, 2}` | `{446, 2}` |
| `cactusLarge` / `obstacle2` | `{332, 2}` | `{652, 2}` |
| `pterodactyl` | `{134, 2}` | `{260, 2}` |
| `cloud` / `backgroundEl` | `{86, 2}` | `{166, 2}` |
| `horizon` (ground line) | `{2, 54}` | `{2, 104}` |
| `moon` | `{484, 2}` | `{954, 2}` |
| `star` | `{645, 2}` | `{1276, 2}` |
| `textSprite` (digits + HI + GAME OVER) | `{655, 2}` | `{1294, 2}` |
| `restart` | `{2, 68}` | `{2, 130}` |
| `collectable` | `{0, 0}` | `{0, 0}` |
| `altGameEnd` | `{32, 0}` | `{64, 0}` |

Ground line definition: `lines: [{sourceX: 2, sourceY: 52, width: 600, height: 12, yPos: 127}]`
(sourceY doubled on HiDPI). `bottomPad: 10`, `hasClouds: true`.

---

## 6. Score, achievements & high score (`distance_meter.ts`)

| Setting | Value |
|---|---|
| Digit sprite size | `10 × 13` px source, `11` px destination spacing, Y = `5` |
| `MAX_DISTANCE_UNITS` | `5` digits (`00000`–`99999`; expands to 6 digits past 99999) |
| `COEFFICIENT` | `0.025` → `displayPoints = round(pixelDistance * 0.025)` |
| `ACHIEVEMENT_DISTANCE` | `100` display points → flash score + play `score-reached.mp3` |
| `FLASH_DURATION` | `1000 / 4 = 250` ms |
| `FLASH_ITERATIONS` | `3` |
| `HIGH_SCORE_HIT_AREA_PADDING` | `4` px |
| HI score text alpha | `0.8` |
| Digit sprite indices | `0–9` digits, `10 = H`, `11 = I` |
| High score reset | click/tap HI → flash; second click → `saveHighScore(0, true)` |

High score is synced through `window.errorPageController`
(`initializeEasterEggHighScore`, `updateEasterEggHighScore`, `resetEasterEggHighScore`,
`onEasterEggGameOver`, `trackEasterEgg`).

---

## 7. Background, clouds & night mode (`horizon.ts`, `cloud.ts`, `night_mode.ts`)

### Horizon (`horizonConfig`, `horizon.ts` lines 377–383)
```
BG_CLOUD_SPEED: 0.2 | BUMPY_THRESHOLD: 0.3 | CLOUD_FREQUENCY: 0.5
HORIZON_HEIGHT: 16 | MAX_CLOUDS: 6
```
Ground is two 600 px tiles; bumpy sections chosen randomly with threshold `0.3`
(`horizon_line.ts` default `bumpThreshold = 0.5` unless overridden).

### Cloud (`cloud.ts` lines 96–103)
```
HEIGHT: 14 | WIDTH: 46 | MAX_CLOUD_GAP: 400 | MIN_CLOUD_GAP: 100
MIN_SKY_LEVEL: 71 | MAX_SKY_LEVEL: 30
```
Cloud X speed = `bgCloudSpeed / 1000 * deltaTime * currentSpeed`.

### Night mode (`night_mode.ts` lines 14–31)
```
PHASES = [140, 120, 100, 60, 40, 20, 0]   // moon sprite X offsets (7 shapes)
FADE_SPEED: 0.035 | HEIGHT: 40 | MOON_SPEED: 0.25
NUM_STARS: 2 | STAR_SIZE: 9 | STAR_SPEED: 0.3 | STAR_MAX_Y: 70 | WIDTH: 20
moon yPos: 30
```
Trigger: every `invertDistance` display points (`700` normal / `350` slow),
`invert(false)` toggles the `inverted` CSS class (dark sky / flipped colors).
`invertFadeDuration = 12000` ms resets the trigger; dark mode also forces night.

---

## 8. Game-over panel (`game_over_panel.ts` lines 15–65)

```
RESTART_ANIM_DURATION: 875 ms | LOGO_PAUSE_DURATION: 875 ms | FLASH_ITERATIONS: 5
animConfig: frames [0, 36, 72, 108, 144, 180, 216, 252], msPerFrame = 875/8 = 109.375
defaultPanelDimensions: textX:0, textY:13, textWidth:191, textHeight:11,
                        restartWidth:36, restartHeight:32
```

---

## 9. Controls, events & states (`offline.ts` lines 89–135)

Key codes:
```
jump:    [38 (ArrowUp), 32 (Space)]
duck:    [40 (ArrowDown)]
restart: [13 (Enter)]
```
Touch / pointer: `touchstart` / `pointerdown` = jump; `touchend` / `pointerup` = release.
Gamepad (arcade mode): button `0` → key 38 (jump), button `1` → key 40 (duck),
button `9` → key 13 (restart).
Other events: `resize` (debounced 250 ms), `visibilitychange` / `blur` / `focus`
(pause & resume), `gamepadconnected`, `webkitAnimationEnd`.

T-Rex states (`trex.ts` `Status` enum): `CRASHED`, `DUCKING`, `JUMPING`, `RUNNING`, `WAITING`.
Runner flags: `activated`, `playing`, `playingIntro`, `crashed`, `paused`, `inverted`,
`isDarkMode`, `hasSlowdownInternal`, `hasAudioCuesInternal`.

Crash feedback: `playSound(HIT)` + `vibrate(200)` on mobile.

---

## 10. Audio (`sounds/`, `offline.ts`, `generated_sound_fx.ts`)

| Sound | File | Trigger |
|---|---|---|
| `BUTTON_PRESS` | `sounds/button-press.mp3` | jump start / restart |
| `HIT` | `sounds/hit.mp3` | collision → `gameOver()` |
| `SCORE` | `sounds/score-reached.mp3` | every 100-point achievement |

Generated Web Audio tones (a11y audio-cue mode, `generated_sound_fx.ts`):
```
playNote: 2 detuned triangle oscillators (freq+1, freq-2) through gain + optional StereoPanner
background():   493.883 Hz (0.116s) → 659.255 Hz (0.232s), then loopFootSteps()
loopFootSteps(): every 280 ms → 73.42 Hz (0.05s, vol .16) + 69.30 Hz (0.116s, vol .16)
cancelFootSteps(): 103.83 Hz + 116.54 Hz (0.232s, vol .02)
collect():       830.61 Hz (0.116s) → 1318.51 Hz (0.232s)
jump():          659.25 Hz (0.116s) → 880 Hz (0.232s), vol .3, pan -0.6
```
Audio cue proximity: `threshold + threshold * log10(currentSpeed / config.speed)`.
Audio cue mode also disables iOS audio (`IS_IOS` early return in `loadSounds`).

---

## 11. Quick "what to edit for X" cheat sheet

| I want to… | Edit |
|---|---|
| Make the dino jump higher | `trex.ts` → `normalJumpConfig` (`initialJumpVelocity`, `gravity`, `maxJumpHeight`, `minJumpHeight`) |
| Change fall / fast-drop speed | `trex.ts` → `dropVelocity`, `speedDropCoefficient`; `offline.ts` → `speedDropCoefficient` |
| Make the game faster / slower | `offline.ts` → `normalModeConfig.speed`, `.maxSpeed`, `.acceleration` |
| Make obstacles harder/easier | `offline.ts` → `gapCoefficient`, `clearTime`, `maxObstacleDuplication`; `obstacle.ts` → `maxGapCoefficient`, `maxObstacleLength`; `offline_sprite_definitions.ts` → `minGap`, `minSpeed`, `multipleSpeed` |
| Add a new obstacle | Add to `obstacles[]` in `offline_sprite_definitions.ts` + art in the sprite sheet + entry in `SpritePositions` |
| Change hitboxes | `offline_sprite_definitions.ts` → `collisionBoxes`; `trex.ts` → `collisionBoxes` |
| Change score rate | `distance_meter.ts` → `Config.COEFFICIENT` (0.025), `ACHIEVEMENT_DISTANCE` (100), `MAX_DISTANCE_UNITS` (5) |
| Change day/night frequency | `offline.ts` → `invertDistance` (700), `invertFadeDuration`; `night_mode.ts` → `FADE_SPEED`, `PHASES` |
| Change controls | `offline.ts` → `runnerKeycodes` |
| Change artwork | `images/default_100_percent/offline/100-offline-sprite.png` and `images/default_200_percent/offline/200-offline-sprite.png` + sprite positions |
| Change sounds | `sounds/*.mp3` or base64 `<audio>` in `standalone_js_reference/index.html` |
| Change colors/UI | `neterror.css`, `trex.css`, `custom.css`, `canvasCtx.fillStyle` in `offline.ts` |

---

## 12. Source & license

Official upstream: `chromium/src/components/neterror/resources/` on
`https://github.com/chromium/chromium/tree/main/components/neterror/resources`
(BSD-style Chromium license; see `OWNERS` / Chromium `LICENSE`).
Standalone JS reference: `https://github.com/devfolioco/t-rex-runner-game`
(ES6 port of Chromium 2024 source; see `standalone_js_reference/LICENSE`).
