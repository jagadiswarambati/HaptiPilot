# HaptiPlot — Feel Equations Move

An offline Android maths lab for blind and low-vision STEM students. Change an equation by tilting a phone, explore the difference from a target graph through vibration and sound, and discover how mathematical parameters affect its shape.

*Proposed for TechQuest × iQOO 16 Series Sneak Peek, Hyderabad.*

**Status:** Concept and implementation plan. A working APK, physical iQOO testing and student validation are pending.

## At a glance

| | |
|---|---|
| Problem | Fixed tactile diagrams make parameter changes difficult to explore. |
| Idea | Tilt to change a parameter and feel the difference from a target. |
| Users | Blind and low-vision STEM students and educators |
| Stack | Kotlin, Jetpack Compose, ViewModel, StateFlow, Android sensors, haptics and audio |
| MVP | One quadratic matching activity in 150 minutes |

## The problem

Learning a quadratic involves more than recognising its shape. Students need to understand how changing its parameters moves the vertex, changes its opening direction and width, and shifts the graph. Raised-line diagrams provide valuable tactile representations but are not easily modified once produced. Audio graph exploration is another established approach.

HaptiPlot explores a complementary learning activity: change a parameter, feel the difference from a target at a chosen point, and adjust again. The goal is to support mathematical experimentation without requiring sight or specialised tactile displays.

## How it works

1. **Tilt-to-Transform:** Select `a`, `h` or `k`, enable tilt mode and tilt the phone from a calibrated neutral position to change the selected parameter. Disable tilt to lock the value. Accessible stepper buttons offer the same operation without tilt.
2. **Choose a point:** Move along the x-axis by touch or use previous/next x controls.
3. **Differential Haptic Engine:** Faster vibration pulses represent a larger difference between the current and target curves. Distinct audio tones and on-demand spoken feedback communicate whether the current curve is above or below the target.
4. **Solve by Feel:** Check the sampled curve against the target, rather than declaring success at a single matching point.
5. **Educator View:** Display both curves, current parameters and error regions. Screen Curtain hides the visual graph while keeping interaction active.

### Example: match a quadratic

Current function: `f(x) = a(x − h)² + k`, initially `x²`.

Target: `g(x) = 2(x − 1)² − 2`.

| x | −1 | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|---:|
| Current f(x) | 1 | 0 | 1 | 4 | 9 |
| Target g(x) | 6 | 0 | −2 | 0 | 6 |
| Signed error d(x) | −5 | 0 | +3 | +4 | +3 |

At x = 0, both curves match locally. At x = 2, the current curve is four units above the target. The student adjusts the parameters towards `a = 2`, `h = 1`, `k = −2`.

This is a mathematical comparison task, not a freehand drawing test.

## Technical architecture

```mermaid
flowchart TD
    A[Phone motion sensors] --> B[SensorManager: gravity or accelerometer]
    B --> C[Neutral calibration, low-pass α = 0.2, dead zone ±8°]
    C --> D[Bounded 0.5 steps every 350 ms]
    E[Compose accessible parameter steppers] --> D
    F[Touchscreen or previous/next x] --> G[Compose input: probe coordinate]
    D --> S[ViewModel + StateFlow]
    G --> S
    T[Predefined target function] --> S
    S --> H[Pure Kotlin quadratic engine]
    H --> I[Signed error: d = f - g]
    I --> J[Feedback controller: magnitude to pulse interval]
    I --> K[Feedback controller: sign to tone and status]
    H --> L[17-point match check: max error ≤ 0.10]
    S --> M[Compose Canvas: Educator View and Curtain]
    J --> N[VibratorManager + VibrationEffect]
    K --> O[AudioTrack + offline TTS or TalkBack announcements]
    L --> O
    N --> P[Student feels, hears and adjusts]
    O --> P
    P --> A
    P --> E
    P --> F
```

All computation is local. The core requires no camera, backend, cloud AI or proprietary iQOO SDK. The diagram represents the proposed implementation, not a deployed system.

### Mathematical and feedback engine

- **Domain:** x ∈ [−1, 3].
- **Parameter bounds:** a ∈ [−3, −0.5] ∪ [0.5, 3]; h, k ∈ [−4, 4]. Step size: 0.5. Tilt and steppers share the same bounded update logic. Skip zero when crossing between −0.5 and +0.5.
- **Tilt:** store neutral roll θ₀ when enabled; apply a low-pass filter with α = 0.2 and a ±8° dead zone relative to neutral. Outside the dead zone, roll right increases and roll left decreases the selected parameter by one step every 350 ms. Disable tilt to lock the value.
- **Local error:** `d(x) = f(x) − g(x)`. For |d| > 0.10, pulse interval = `clamp(600 − 100 × |d|, 120, 600)` ms. Positive error uses 880 Hz; negative error uses 440 Hz.
- **Local match:** when |d| ≤ 0.10, stop pulses and report “match here” instead of signed feedback. Local silence is not a global match.
- **Match criterion:** evaluate 17 points at intervals of 0.25, `x_i = −1 + 0.25 × i`, i = 0,…,16. Confirm success only when the maximum sampled absolute error is ≤ 0.10. A separate completion cue distinguishes a sampled-domain match from a local match. This is not proof of exact equality over all real numbers.
- **Feedback scheduling:** use a cancellable coroutine loop with short, bounded pulses; update cadence on meaningful state changes rather than restarting on every sensor event. Cancel pending feedback when interaction stops or the app pauses.

All numeric settings are proposed, untested starting values. At x = 2, d = +4 gives a 200 ms pulse interval and an 880 Hz tone. At x = 0, pulses stop but the initial curve fails the domain check.

## Why iQOO / smartphone hardware?

| Hardware | Implementation role | Public Android interface |
|---|---|---|
| Motion sensors | Calibrated tilt changes equation parameters | `SensorManager`, `TYPE_GRAVITY`, accelerometer fallback |
| Touchscreen | Select the graph coordinate and controls | Compose input and semantics |
| Vibration actuator | Communicate mathematical error magnitude | `VibratorManager`, `VibrationEffect` |
| Speaker | Communicate error direction and status | `AudioTrack`, offline `TextToSpeech` or TalkBack announcements |
| Display | Render both curves and error regions; hide graph in Screen Curtain | Compose Canvas |
| Mobile processor | Evaluate curves and update feedback locally | Native Kotlin |

The iQOO 16 is the intended demonstration platform. Its motion sensing, touch input, haptics and audio are directly relevant to the interaction. The implementation does not depend on advertised touch sampling rates, a particular actuator axis, a gaming coprocessor or exclusive APIs. India-variant specifications and actual device behaviour must be confirmed before claiming device-specific performance.

## Implementation stack

- Native Android, Kotlin, Jetpack Compose, Android Studio; proposed Android 12+ baseline.
- ViewModel + StateFlow as the single source of truth for parameters, probe coordinate, target and interaction state; pure Kotlin functions evaluate both curves.
- Compose Canvas for Educator View and Screen Curtain; accessible Compose buttons and semantics for nonvisual navigation.
- `SensorManager` with `TYPE_GRAVITY` or low-pass-filtered `TYPE_ACCELEROMETER` fallback. Check availability and unregister listeners in `onPause`.
- `VibratorManager` / `VibrationEffect`, with `VIBRATE` permission and hardware capability checks. No reliance on motor-axis selection or amplitude control.
- `AudioTrack` for generated tones and an installed offline `TextToSpeech` voice; check offline voice availability at runtime. When TalkBack is active, use accessible announcements instead of app TTS. Tones remain a fallback if offline speech is unavailable.

### Accessibility by design

Parameter selection, increase/decrease, previous/next x, speak status, tilt enable/disable, match check and Screen Curtain exit should remain accessible through labelled Compose controls with semantics. Use accessible status announcements (such as a polite live region) on meaningful changes when TalkBack is active, not overlapping app TTS or announcements on every sensor event. Screen Curtain hides the graph behind a black interface, not by switching off the physical display. Touch, audio and vibration remain active; Exit and Back restore the graph. TalkBack compatibility must be tested on the actual phone; it is not yet established.

## 150-minute MVP plan

| Time (minutes) | Deliverable |
|---|---|
| 0–30 | Quadratic engine and mathematical checks |
| 30–55 | Accessible controls and TalkBack labels |
| 55–80 | Differential haptic engine |
| 80–100 | Calibrated Tilt-to-Transform |
| 100–120 | Signed audio and Solve by Feel |
| 120–132 | Educator View and Screen Curtain |
| 132–150 | Physical-device tests, fixes and submission |

**MVP:** One predefined quadratic activity, with all core interaction and accessibility features above. The plan assumes a functioning Android development environment and a physical test device. If time runs short, cut Educator View first, then app speech. Keep accessible steppers, haptics and the match check. Future work: more function types.

## Planned 60-second guided demonstration

| Time | Action |
|---|---|
| 0 s | Enable Screen Curtain and hear the task. |
| 10 s | Probe x = 2 and receive the four-units-above cue. |
| 25 s | Tilt a to 2, h to 1 and k to −2. |
| 45 s | Run Solve by Feel to check the sampled domain. |
| 55 s | Reveal Educator View to show the result. |

This is a guided demonstration target, not a claim about student task-completion time.

## How HaptiPlot differs

| Existing approach | Established capability |
|---|---|
| Raised-line diagrams | Physical tactile exploration |
| Ghost Touch | Haptic diagram exploration and graph sonification |
| Tiresia | Audio-haptic figures and function curves |
| Desmos Audio Trace | Graph sonification and parameter controls |
| **HaptiPlot (proposed)** | **Tilt-controlled equation changes with target-relative haptic error and a mathematical matching task** |

The proposed contribution is the combined interaction, not the invention of accessible graphing, vibration feedback or sonification. No first-of-its-kind claim is made.

## Validation and intended impact

Before claiming a functional prototype, test:

- Correct error values and rejection of a single-point false match; verify that a = 2, h = 1, k = −2 passes the sampled-domain check.
- Stable neutral calibration, ±8° dead zone, 350 ms step timing, parameter bounds and zero-skipping for a.
- Distinguishable pulse cadences, 880/440 Hz direction cues, local silence at tolerance and vibration cancellation.
- TalkBack navigation, announcements without duplicate TTS, accessible alternatives and Screen Curtain exit.
- Offline operation in airplane mode on the intended iQOO device.

After the hackathon, pilot one quadratic activity with special educators and blind or low-vision students. Assess task completion, feedback clarity, comfort and understanding of parameter changes. Learning gains and independent usability remain unmeasured. HaptiPlot is intended to complement existing tactile and audio learning tools, not replace them.

## Repository status

This README documents the proposed hackathon MVP. Source code, APK and device-test results are not included at this stage.

## References

- Taibbi et al., *AudioFunctions*, ICCHP 2014. [DOI](https://doi.org/10.1007/978-3-319-08596-8_84). The small study of seven blind participants reported improved graph comprehension; it supports audio graph exploration, not HaptiPlot specifically.
- Ahmetovic et al., *AudioFunctions.web*, W4A 2019. [DOI](https://doi.org/10.1145/3315002.3317560).
- [Android motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion)
- [Android VibrationEffect](https://developer.android.com/reference/android/os/VibrationEffect) · [VibratorManager](https://developer.android.com/reference/android/os/VibratorManager)
- [Android accessibility principles](https://developer.android.com/guide/topics/ui/accessibility/principles)
- [Desmos Audio Trace](https://help.desmos.com/hc/en-us/articles/37064105800333-Audio-Trace)
- [Tiresia for Android](https://play.google.com/store/apps/details?id=it.chialab.tiresia)
- [Android TextToSpeech](https://developer.android.com/reference/android/speech/tts/TextToSpeech)

- [Compose accessibility semantics](https://developer.android.com/develop/ui/compose/accessibility/semantics)
- [Android AudioTrack](https://developer.android.com/reference/android/media/AudioTrack)

---

*A graph should be something every student can move.*
