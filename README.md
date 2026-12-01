# Module6-Microinteraction-Study-Starter
# --- Project: The Midnight Observatory ---
# --- Module: Git 337 - Module 6 Micro-interaction Study ---

Description:
A responsive, one page CSS micro-interaction study with a celestial theme. The page will demonstrate three interactions that help visitors explore and learn about the night sky.

# --- Progress ---
- Update the page title and introductory header.
- Established the shared observatory theme. 
- Customized Specimen 01 as an action control for discovering Orion.
- Used native HTML link to navigate to constellation information.
- Preserved the semantic section heading and accessible labeling. 

- Created specimen 02 with three constellation choices. 
- Used native radio buttons, labels, and a fieldset.
- Grouped the option so only one constellation can be selected. 

- Completed Specimen 03 using native HTML details and Summary.
- Added information about Orion and its three-star belt.
- Preserved keyboard accessibility without JavaScript.

- Established the Midnight Observatory color pallette using CSS custom properties.
- Updated specimen borders and supporting text colors for the dark theme.
- Corrected the action link to navigate to the visible Orion section. 

- Styled the Discover Orion action control.
- Added default, hover, focus-visible, and active states.
- Added a decorative star using a CSS pseudo element and clip path
- Added explicit transitions for transform, background color, and box shadow.

- Styled the constellation selection component with hover, focus-visible, and checked states.
- Added a checkmark to make the selected option easier to identify.
- Adjusted the checkmark's size and positioning after testing because it wa difficult to see beside the constellation name.
- Moved the checkmark to the right side of each selection box for better visibility and a cleaner layout. 

- Styled the Orion disclosure component with default, hover, focus-visible, and open states.
- Used the native details and summary elements to reveal constellation information without JavaScript.
- Added visual feedback through borders, background changes, and the native disclosure indicator. 

- Added a short keyframe animation to the Orion disclosure.
- Used opacity and transform to reveal information without unnecessarily changing document layout.
- Set the animation to run for 300 milliseconds.

- Added prefers-reduce-motion support.
- Removed decorative transitions and movement when reduced motion is requested.
- Preserved hover, focus, checked, and disclosure feedback without relying on animation.

- Conducted keyboard testing of all three specimens.
- Checked focus visibility, keyboard activation, radio-group navigation, and disclosure controls. 

# --- Testing ---
# Keyboard Testing
Result: Pass
- Tested all three specimens using only the keyboard
- Discovered Orion displayed a visible focus indicator and activated with Enter
- Constellation choices responded to arrow keys
- The selected constellation was visually identifiable
- Orion's Story opened and closed using Enter and Space
- Focus indicators remained visible throughout testing.

# Pointer Testing
Result: Pass
- Tested hover and active states on Discover Orion.
- Confirmed constellation choices respond to hover.
- Verified the selection checkmark updates correctly.
- Confirmed the Orion disclosure opens and closes with a click
- Verified the reveal animation replays every time.
- No additional repairs were needed.

# Reduced-Motion Testing
Result: Pass
- Emulated prefers-reduced-motion: reduce in Chrome DevTools.
- Confirmed decorative movement and animation were disabled.
- Verified selection indicators and focus outlines remained visible. 
- No repairs were needed.

# Responsive and Zoom Testing
-Result: Pass
- Tested the layout at a 320px viewport width.
- Tested the website at 200% browser zoom.
- Confirmed all three specimen remained readable and usable.
- No horizontal scrolling, overlapping content, or clipping.
- All interactions continued working correctly.
- No repairs were needed.

# Effects off Testing
-Result: Pass
- Temporarily disabled decorative CSS effects in Chrome DevTools.
- Confirmed Discover Orion remained readable and functional.
- Verified constellation selections remained identifiable.
- Confirmed the disclosure worked without animation.
- No repairs were needed.

# Performance Testing
-Result: no noticeable issues
- Recorded interactions using Chrome DevTools performance.
- Tested the action link, constellation selection, and disclosure.
- Interactions appeared smooth and responsive.
- No noticeable delays or visual stuttering were observed.
- Detailed performance metrics were not fully analyzed.
- No changes were needed based on these observations.

# Links
https://baileyjoy.github.io/Module6-Microinteraction-Study-Starter/

https://github.com/baileyjoy/Module6-Microinteraction-Study-Starter
