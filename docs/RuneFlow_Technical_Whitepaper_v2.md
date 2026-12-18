# RuneFlow: Visual Anchors for Programmable Desktop Automation

Dariush Sabzevari · RuneFlow · https://runeflow.ai
December 18, 2026 | Technical whitepaper, version 2

**Abstract.** RuneFlow is a desktop automation product that turns demonstrated actions into reusable, configurable workflows. It records clicks and keyboard input, captures visual anchors around click targets, preserves timing between events, and supports editing and repeated execution. During replay, computer vision and an optional vision-language model relocate recorded targets on the current screen. Stored offsets recover the intended interaction point, while configurable delays and loop controls preserve the sequence of work. Workflows are represented as JSON with associated image assets, and the public core includes a Python script generator. RuneFlow has existing customers and a commercial desktop application; its open-source core exposes the recording and execution mechanisms. This paper presents the product architecture, workflow representation, hybrid localization process, temporal controls, and path toward a personal digital worker.

## 1. Introduction

RuneFlow was built around a practical requirement: a person should be able to demonstrate a task on their computer, refine the steps and timing, and run that task again. The resulting workflow needs to preserve the visual target of an action, the intended click point, the order of operations, and the pauses required by the application. These elements together form an executable description of work.

RuneFlow is an operating desktop product with existing customers. The commercial application includes recording, workflow editing, timing configuration, loop controls, and export functions. The public repository contains an extracted execution core, with an initial commit dated March 31, 2026. The desktop shell and commercial licensing layer remain separate from that release. Product and customer context in this paper is supplied by RuneFlow’s founder; technical descriptions of the released core are tied to the source references below. [1,8]

The architecture integrates three ideas: visual anchors preserve target identity across repeated runs; a programmable event sequence captures timing and control; and model-assisted localization extends the ways a recorded target can be found. A user can inspect the workflow as steps, a JSON document, and, through the supplied generator, Python source.

## 2. System Architecture

RuneFlow separates the product interface from the execution engine. The desktop layer gives the person controls for recording, editing, configuration, and playback. The core persists a workflow, resolves visual targets, and translates its events into mouse and keyboard actions. That separation allows the same recording to be revisited, adjusted, and reused without repeating the original manual demonstration. [1,2,4,7]


| Layer | Responsibility |
| --- | --- |
| Desktop application | Record work; edit steps and delays; configure loops; manage playback and exports. |
| Workflow representation | Store ordered events in JSON, with image assets and per-target metadata. |
| Localization | Locate saved anchors using OpenCV or a VLM proposal checked against the current screen. |
| Execution | Apply event timing and pointer settings; issue clicks and key presses; repeat the workflow. |
| Generated artifacts | Preserve the recording and emit Python for coordinate-based playback. |

**Table 1.** Product layers and responsibilities. The desktop editor is part of the commercial application; the remaining mechanisms are represented in the public core. [1-7]

## 3. Visual Recording and Workflow Representation

The recorder observes click presses and keyboard presses with timestamps relative to the start of a session. For each click it captures a small image surrounding the interaction point. The default crop is 48 by 48 pixels, with a configurable anchor size. The crop becomes a visual reference for the interface element at that step. [2,5]

An anchor record contains an image path, dimensions, matching confidence, timeout, and the click’s horizontal and vertical offset within the image. These offsets matter: identifying the top-left corner of a target image is different from identifying the intended point inside that target. The replay engine combines the recovered image location with the stored offsets to reconstruct the click. [2,4]

A workflow W is an ordered sequence of events. Each event contains its action type and delay, plus either a key value or click coordinates and optional anchor metadata. Event timestamps are converted into nonnegative elapsed delays. The recorder saves the sequence as versioned JSON and copies anchor images into an accompanying assets directory. [2]

```json
{
  "version": "1.0", "events": [{
    "type": "click", "delay": 0.42, "x": 640, "y": 410,
    "button": "Button.left",
    "anchor": {"path": "assets/step_0000.png",
               "ox": 24, "oy": 18, "w": 48, "h": 48,
               "conf": 0.9, "timeout": 4.0}
  }]
}
```

**Listing 1.** A click event with a visual anchor, relative click position, matching configuration, and inter-event delay. The image asset is part of the workflow.

This representation exposes the workflow as a program that can be inspected and changed. A user can adjust a pause, revise a step, or change the number of repetitions while retaining the recorded visual context. The desktop application provides editing controls; the public JSON format supplies an inspectable representation of the saved sequence.

## 4. Hybrid Target Localization

A saved anchor makes the intended visual target available at replay time. RuneFlow searches for that target in the current screen instead of relying exclusively on the original absolute coordinates. The matching process supports changes in target position and a configured range of scale variation. Its effectiveness depends on the target’s appearance and on how distinctive the anchor is within the screen. [3]

```mermaid
flowchart TD
 A["Recorded click + visual anchor"] -->|"VLM enabled"| B["VLM location proposal"]
 A -->|"VLM disabled"| C["OpenCV anchor search"]
 B --> D["Local visual verification"]
 D -->|"Not verified"| C
 D -->|"Verified"| E["Delay + reconstructed click"]
 C --> F["Matched target"]
 F --> E
```

Figure 1. Target resolution in the published core. [3,4,6]

### 4.1 Deterministic image matching

The OpenCV path evaluates the anchor in color, grayscale, and edge representations using normalized template correlation. It searches across a configured scale sweep, whose default values range from 0.85 to 1.10, and selects the strongest match. A second-candidate comparison supports a configurable uniqueness margin. Optional verification checks the candidate against a newly captured screen image. Search confidence, polling, region restriction, and timeout are configurable. [3,5]

### 4.2 Vision-language localization

The VLM path supplies both the current screen and the saved anchor image to an OpenAI-compatible vision endpoint. The request asks for the template’s top-left coordinates in JSON. RuneFlow then checks the proposed region with local image matching. In the published runner, VLM mode tries this route first; an unsuccessful proposal falls through to OpenCV search. With VLM mode off, matching proceeds directly through OpenCV. [4,6]

The model is therefore given a specific visual reference for the interaction. The workflow retains the action sequence, while the model assists with locating a target in the current interface. The bridge supports endpoint configuration through LM_BASE, LM_MODEL, and LM_API_KEY, including a localhost endpoint suitable for a locally hosted model. [6]

### 4.3 Reconstructing the action

For a resolved anchor origin a, stored offset o, and configured jitter j, the click point used by the runner is:

p = a + o + j. &nbsp;&nbsp;&nbsp; (1)

PyAutoGUI moves the pointer to this point and issues the recorded mouse-button click. Keyboard events are replayed as key presses. When localization cannot resolve an anchor, configuration determines whether to fall back to recorded coordinates or skip that step. The fallback policy is separate from the visual matcher. [4,5]

## 5. Temporal Control and Repeated Execution

A desktop workflow is a sequence in time. A dialog must appear before a click, and an application may need a pause between operations. RuneFlow records elapsed time between events and exposes timing parameters alongside its visual controls. For recorded event times t(i), the stored delay and runtime delay are: [2,4]

d(i) = max(0, t(i) - t(i-1)); &nbsp; d'(i) = d(i) · u(i). &nbsp;&nbsp; (2)

Here u(i) is sampled uniformly between the configured slow_scale and fast_scale values. Equal endpoints produce a fixed multiplier. Event delay, pointer movement duration, image-search timeout, model-request timeout, and loop count are distinct controls. This lets the workflow preserve its sequence while changing execution pace. [4,5,7]


| Control | Role |
| --- | --- |
| Per-event delay | Preserve or edit the interval associated with each recorded step. |
| Delay multipliers | Apply a fixed or randomized scaling factor to recorded delays. |
| Pointer timing and jitter | Configure movement duration and bounded coordinate variation. |
| Search and model timeouts | Bound individual matching attempts and model requests. |
| Retry settings | Configure repeated localization attempts and step-level wait limits. |
| Loop count and stop control | Repeat the event sequence and request interruption with Escape. |

**Table 2.** Timing and repetition controls represented in the core. Timing limits are configuration parameters; they are not end-to-end latency guarantees. [4,5,7]

The published runner resolves the target, applies the recorded delay, and then executes the action. Looping repeats the saved event sequence. Edits made to the saved workflow define subsequent execution; this paper does not assume that the public runner reloads a recording during an active loop.

## 6. Workflow Editing and Code Generation

The desktop product’s editing interface makes the recorded workflow a working asset. Step order and timing can be refined, repetition can be configured, and the result can be saved for later execution. The JSON representation preserves the relationship between each action and its image anchor, allowing the workflow to remain understandable outside the graphical editor.

The public exporter implements generate_runner_py(), which creates Python source containing the JSON path, delay multipliers, jitter configuration, a loop limit, and a stop listener. The emitted script reads the saved events and replays clicks and key presses. This provides a generated-code route for running a recording in a separate Python process. [7]

The public Python template is a coordinate-playback export. The full anchor-search and VLM behavior resides in the main RuneFlow runner. These are two execution modes with different capabilities. Preserving the full visual runtime in generated exports is a useful extension of the same artifact-based design.

## 7. Product Use and Operating Model

RuneFlow’s product workflow is direct: demonstrate a task, inspect the captured sequence, configure its steps and timing, test playback, and reuse it. Existing customers are part of the product’s development context. This paper describes the system rather than reporting customer identities, adoption totals, or a quantitative performance study.

The approach is suited to repeatable interaction sequences in desktop applications, internal tools, and interfaces for which an application-specific API is unavailable or impractical. A person supplies the initial procedure, while the saved sequence and anchors carry that procedure into later runs. Application focus, screen access, stable target appearance, and appropriate input permissions remain operating requirements.

Recordings and anchor images are stored as local files by the core. With model assistance, data handling also depends on the configured endpoint: a local endpoint can keep inference on the machine, while a remote endpoint receives the images supplied to it. Workflow owners should choose their endpoint and retain only the recording assets needed for the task. [2,6]

Reliability should be evaluated against the actual applications and display settings being automated. Useful measures include completion rate, incorrect-action rate, recovery rate, execution latency, and the time a person spends correcting a workflow. This edition presents architecture and implementation details; it makes no numerical benchmark claim.

## 8. From Workflows to Personal Digital Workers

Reusable visual workflows can form an execution layer beneath a broader personal digital worker. A higher layer could select a saved procedure from a user’s goal, schedule it, preserve approved context, and return decisions that require the person’s judgment. The existing product supplies recording and execution capabilities on which that direction can build.

The next architecture should make workflow preconditions, completion checks, permissions, and recovery behavior explicit. Extending export parity, improving display-coordinate handling, and verifying targets immediately before consequential actions are practical engineering priorities. Persistent memory, cross-device continuity, and goal-based orchestration belong to the future product layer.

The human-centered objective is to give people more room for the work they value. Repetitive setup and administration can be delegated, while decisions, creative choices, and learning remain available to the person. RuneFlow’s inspectable steps and editable execution provide a foundation for that relationship.

## 9. Conclusion

RuneFlow combines a working desktop product with an inspectable visual automation core. Its architecture turns demonstrations into reusable workflow programs by preserving visual anchors, relative click positions, temporal structure, and repetition controls. JSON recordings and generated Python make those workflows tangible artifacts. The resulting system provides a practical foundation for programmable desktop work and for a future personal digital worker directed by its user.

## References

Technical references are pinned to the initial core commit, 0145cac4b203cbe290e2c4c8e2a64415b2db5037, dated March 31, 2026. This paper is the December 2026 technical edition.

[1] RuneFlow. Initial core release and repository overview. [0145cac4b203cbe290e2c4c8e2a64415b2db5037](https://github.com/Darsabz/runeflow/commit/0145cac4b203cbe290e2c4c8e2a64415b2db5037).

[2] RuneFlow. Recorder, event normalization, and JSON serialization. [recorder.py](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/recorder.py).

[3] RuneFlow. Visual matching, scale search, and verification. [vision.py](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/vision.py).

[4] RuneFlow. Workflow runner and execution controls. [runner.py](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/runner.py).

[5] RuneFlow. Recorder, replay, and VLM configuration. [config.py](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/config.py).

[6] RuneFlow. Vision-language endpoint bridge. [vlm.py](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/vlm.py).

[7] RuneFlow. Python runner generator and command-line controls. [exporters.py](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/exporters.py). [CLI source](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/runeflow/cli.py).

[8] RuneFlow. Original architecture whitepaper. [runeflow_whitepaper.md](https://github.com/Darsabz/runeflow/blob/0145cac4b203cbe290e2c4c8e2a64415b2db5037/docs/runeflow_whitepaper.md).
