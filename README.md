# HaptiPlot — Feel Equations Move

**An offline Android maths lab where blind and low-vision STEM students reshape a graph by tilting a phone, then compare it with a target through vibration and sound.**

TechQuest × iQOO 16 Series Sneak Peek, Hyderabad · **Status: concept stage** (no source code, APK or device testing yet)

## At a glance

| | |
|---|---|
| **Problem** | Embossed graphs cannot easily be changed, so it is hard to experience what each parameter of a quadratic does. |
| **Idea** | Tilt to change `a`, `h` or `k`; feel how far the curve is from the target; adjust again. |
| **Users** | Blind and low-vision STEM students, with an Educator View for teachers |
| **Built on** | Kotlin, Android motion sensors, touch, vibration, audio. No backend or cloud AI. |
| **MVP** | One quadratic matching activity, planned for a 150-minute build |

## The problem

Learning a quadratic involves more than recognising its shape. Students need to understand how changing its parameters moves the vertex, changes its opening direction and width, and shifts the graph. Raised-line diagrams provide valuable tactile representations but are not easily modified once produced. Audio graph exploration is another established approach.

HaptiPlot explores a complementary learning activity: change a parameter, feel the difference from a target at a chosen point, and adjust again. The goal is to support mathematical experimentation without requiring sight or specialised tactile displays.

## How it works

1. **Tilt-to-Transform:** Select `a`, `h` or `k`, enable tilt mode and tilt the phone from a calibrated neutral position to change the selected parameter. Disable tilt to lock the value. Accessible stepper buttons offer the same operation without tilt.
2. **Choose a point:** Move along the x-axis by touch or use previous/next x controls.
3. **Differential Haptic Engine:** Faster vibration pulses represent a larger difference between the current and target curves. Distinct audio tones and on-demand spoken feedback communicate whether the current curve is above or below the target.
4. **Solve by Feel:** Check the sampled curve against the target, rather than declaring success at a single matching point.
5. **Educator View:** Display both curves, current parameters and error regions. Screen Curtain hides the visual graph while keeping interaction active.

## Example: match a quadratic

Current function: `f(x) = a(x − h)² + k`, initially `x²`.

Target: `g(x) = 2(x − 1)² − 2`.

| x | −1 | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|---:|
| Current f(x) | 1 | 0 | 1 | 4 | 9 |
| Target g(x) | 6 | 0 | −2 | 0 | 6 |
| Signed error d(x) | −5 | 0 | +3 | +4 | +3 |

At x = 0, both curves match locally. At x = 2, the current curve is four units above the target. The student adjusts the parameters towards `a = 2`, `h = 1`, `k = −2`.

This is a mathematical comparison task, not a freehand drawing test.

## How HaptiPlot differs

| Existing approach | Established capability |
|---|---|
| Raised-line diagrams | Physical tactile exploration |
| Ghost Touch | Haptic diagram exploration and graph sonification |
| Tiresia | Audio-haptic figures and function curves |
| Desmos Audio Trace | Graph sonification and parameter controls |
| **HaptiPlot (proposed)** | **Tilt-controlled equation changes with target-relative haptic error and a mathematical matching task** |

The proposed contribution is the combined interaction, not the invention of accessible graphing, vibration feedback or sonification. No first-of-its-kind claim is made.

## Architecture

```mermaid
flowchart TD
    A[Phone motion sensors] --> B[SensorManager: gravity or accelerometer]
    B --> C[Neutral calibration, filtering, dead zone]
    C --> D[Bounded parameter updates: a, h, k]
    E[Accessible parameter steppers] --> D
    F[Touchscreen or previous/next x] --> G[Probe coordinate x]
    D --> H[Kotlin quadratic engine]
    G --> H
    T[Predefined target function] --> H
    H --> I[Signed error: d = f - g]
    I --> J[Magnitude: pulse scheduler]
    I --> K[Sign: audio and speech]
    H --> L[Sampled-domain match check]
    H --> M[Educator View]
    J --> N[Vibration actuator]
    K --> O[Speaker]
    L --> O
    N --> P[Student feels, hears and adjusts]
    O --> P
    P --> A
    P --> E
    P --> F
```

All computation is local. The core requires no camera, backend, cloud AI or proprietary iQOO SDK. The diagram represents the proposed implementation, not a deployed system.

### Maths and feedback engine

- **Domain:** x in [−1, 3].
- **Parameter updates:** bounded steps of 0.5; proposed bounds: a from −3 to 3 (excluding zero), h and k from −3 to 3. Tilt dead zone and step timing to be tuned on the test phone.
- **Local error:** `d(x) = f(x) − g(x)`; magnitude `abs(d)` controls pulse cadence and sign controls audio direction.
- **Match criterion:** sample 41 points at intervals of 0.1 across the domain. Confirm a match when the maximum sampled absolute error is at most 0.1. This is a sampled-domain tolerance, not proof of exact equality over all real numbers.
- **Feedback:** schedule short, bounded pulses rather than restarting vibration on every sensor event. Cancel pending pulses when interaction stops. Local silence while probing indicates a local match within a proposed tolerance of 0.1; a separate completion cue indicates a successful domain check.

Pulse timings and audio mappings are proposed design choices, not measured or validated settings.

## Why a smartphone, and why iQOO 16

| Hardware | Implementation role | Public Android interface |
|---|---|---|
| Motion sensors | Calibrated tilt changes equation parameters | `SensorManager`, `TYPE_GRAVITY`, accelerometer fallback |
| Touchscreen | Select the graph coordinate and controls | `MotionEvent`, native accessible controls |
| Vibration actuator | Communicate mathematical error magnitude | `VibratorManager`, `VibrationEffect` |
| Speaker | Communicate error direction and status | `ToneGenerator` or local audio, `TextToSpeech` |
| Mobile processor | Evaluate curves and update feedback locally | Native Kotlin |

The iQOO 16 is the intended demonstration platform. Its motion sensing, touch input, haptics and audio are directly relevant to the interaction. The implementation does not depend on advertised touch sampling rates, a particular actuator axis, a gaming coprocessor or exclusive APIs. India-variant specifications and actual device behaviour must be confirmed before claiming device-specific performance.

## Accessibility by design

Parameter selection, increase/decrease, previous/next x, speak status, tilt enable/disable, match check and Screen Curtain exit should remain accessible through labelled native controls. Screen Curtain hides the graph, not the physical display or app interaction. TalkBack compatibility must be tested on the actual phone; it is not yet established.

## Implementation stack

- Native Android, Kotlin, Android Studio; proposed Android 12+ baseline.
- Custom graph View for Educator View; standard accessible buttons for nonvisual navigation.
- `SensorManager` with neutral calibration and filtered accelerometer fallback.
- `VibratorManager` / `VibrationEffect`, with `VIBRATE` permission and hardware capability checks.
- Local audio cues and an installed offline TTS voice; bundled prompts or tones as fallback.

## Build plan and demo

| Time (minutes) | Deliverable |
|---|---|
| 0–30 | Quadratic engine and mathematical checks |
| 30–55 | Accessible controls and TalkBack labels |
| 55–80 | Differential haptic engine |
| 80–100 | Calibrated Tilt-to-Transform |
| 100–120 | Signed audio and Solve by Feel |
| 120–132 | Educator View and Screen Curtain |
| 132–150 | Physical-device tests, fixes and submission |

**MVP:** One predefined quadratic activity, with all core interaction and accessibility features above. The plan assumes a functioning Android development environment and a physical test device. Camera worksheet import, polynomial fitting, trigonometry and calculus are future work, not build-day requirements.

### 60-second demonstration (planned)

| Time | Action |
|---|---|
| 0 s | Enable Screen Curtain and hear the task. |
| 10 s | Probe x = 2 and receive the four-units-above cue. |
| 25 s | Adjust a, h and k towards the target. |
| 45 s | Run Solve by Feel to check the sampled domain. |
| 55 s | Reveal Educator View to show the result. |

This is a guided demonstration target, not a claim about student task-completion time.

## Validation and intended impact

Before claiming a functional prototype, test:

- Correct error values and rejection of a single-point false match; verify that a = 2, h = 1, k = −2 passes the sampled-domain check.
- Stable neutral calibration, bounded steps and accidental-tilt prevention.
- Distinguishable pulse cadences, correct audio direction and vibration cancellation.
- TalkBack navigation, accessible alternatives and Screen Curtain exit.
- Offline operation in airplane mode on the intended iQOO device.

After the hackathon, pilot one quadratic activity with special educators and blind or low-vision students. Assess task completion, feedback clarity, comfort and understanding of parameter changes. Learning gains and independent usability remain unmeasured. HaptiPlot is intended to complement existing tactile and audio learning tools, not replace them.

## References

- Taibbi et al., *AudioFunctions*, ICCHP 2014. [DOI](https://doi.org/10.1007/978-3-319-08596-8_84). The small study of seven blind participants reported improved graph comprehension but longer task times; it supports audio graph exploration, not HaptiPlot specifically.
- Ahmetovic et al., *AudioFunctions.web*, W4A 2019. [DOI](https://doi.org/10.1145/3315002.3317560).
- [Android motion sensors](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion)
- [Android VibrationEffect](https://developer.android.com/reference/android/os/VibrationEffect) · [VibratorManager](https://developer.android.com/reference/android/os/VibratorManager)
- [Android accessibility principles](https://developer.android.com/guide/topics/ui/accessibility/principles)
- [Desmos Audio Trace](https://help.desmos.com/hc/en-us/articles/37064105800333-Audio-Trace)
- [Tiresia for Android](https://play.google.com/store/apps/details?id=it.chialab.tiresia)
- [Android TextToSpeech](https://developer.android.com/reference/android/speech/tts/TextToSpeech)

---

*A graph should be something every student can move.*
