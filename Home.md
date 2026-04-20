# Acoustic Drive: High-Speed Hierarchical Screen Reader

## Overview
Acoustic Drive is an experimental, luxury-aesthetic web interface designed to test the limits of non-visual, auditory-driven data navigation. Traditional screen readers force users into slow, linear traversal of DOM elements. Acoustic Drive completely discards the DOM in favor of a specialized data structure, allowing users to skim data at hundreds of words per minute using spatial "gears."

---

## Research Gaps Solved
Standard screen readers (like VoiceOver or NVDA) suffer from several critical Human-Computer Interaction (HCI) gaps when dealing with high-speed skimming. We designed Acoustic Drive to explicitly solve these:

### 1. The Overshoot Problem
When navigating at high speeds (e.g., 50 words per minute), human cognitive recognition and motor response delays (approx. 500ms) guarantee that a user will "overshoot" their target before they physically hit the brake. 
*   **Our Solution: Elastic Rewind.** Acoustic Drive strictly tracks the exact `TrieNode` successfully emitted by the `window.speechSynthesis` API. When the user initiates a hard stop (`A`), the visual pointer snaps exactly back to the node the user *last heard*, granting 100% motor delay forgiveness.

### 2. Spatial Disorientation
Rapidly traversing deep folder hierarchies causes users to lose their mental map of the database.
*   **Our Solution: Clutch Pausing.** Changing vertical depth levels (gearing up or down) triggers a strict 2.0-second spatial freeze. This gives the user cognitive breathing room to process the new category before horizontal skimming resumes.

---

## Visual Architecture

The interface supports two distinct rendering modes that share the exact same state (WPM, Audio Engine, Gear Level):

### 1. The End-User View
A luxury, full-screen scroller utilizing Virtualized Rendering. Only the 15 items immediately surrounding the active node are rendered, heavily optimizing DOM load.

![End User View](./assets/user_view.png)

### 2. The Developer Dashboard
A structural debugger that swaps the list for a visual representation of the underlying Trie data structure. Rather than drawing the entire unreadable tree, it dynamically isolates and renders only the 5 specific depth-rows belonging to the active path, visibly demonstrating the $O(1)$ sibling-hopping mechanic in real-time.

![Developer View](./assets/dev_view.png)

---

## Problems Encountered & Fixes

Throughout the development cycle, we engineered solutions for several critical technical blockers:

1.  **Frame-Rate Decoupling**
    *   *Problem*: Tying the data traversal speed to the `AudioAnnouncer`'s `onend` event caused massive stuttering because the Web Speech API is incredibly slow to fire events.
    *   *Fix*: We decoupled the navigation physics loop into a 60 FPS `requestAnimationFrame` loop. The engine tracks theoretical position using `hopProgress` and forces the Audio API to keep up by aggressively canceling and throttling utterances.
2.  **CSS Grid Blowout**
    *   *Problem*: The Developer Tree View rendered 17+ nodes horizontally. Because CSS Grid columns use `min-width: auto` by default, this caused the visualizer to blow past 100vw, completely breaking the layout and pushing the right-hand metrics sidebar off the screen.
    *   *Fix*: Applied `min-width: 0` and `min-height: 0` to the flex and grid containers (`.viewport-primary` and `.viewport-overflow`), forcing the massive DOM trees to be strictly clipped by the boundaries.
3.  **Jarring Motor Responses**
    *   *Problem*: Originally, the "Elastic Rewind" fired every single time the user shifted gears, causing a jarring visual snap backward when they were simply trying to slow down.
    *   *Fix*: Decoupled the rewind from the transmission. Shifting gears now smoothly reduces velocity, while the Exact-Node Rewind is exclusively mapped to the "Hard Brake" command.
