# Milestone 1 (individual)

Project: Gesture-Controlled Virtual Mouse
Module: Mouse control, safety and testing
Report date: 24-12-2026
Hours spent: 4

## 1. What I did in this milestone
- I studied which mouse actions the project needs
- I studied how PyAutoGUI moves and clicks the mouse
- I studied how camera positions map to screen positions
- I studied how smoothing reduces cursor shaking
- I listed safety rules such as the fail-safe and Escape key
- I noted how held mouse buttons should be released
- I planned test cases that use mocks instead of the real mouse
- I planned my mouse control work for the next milestone

## 2. The problem from my module's side
A physical mouse needs contact and manual operation. Our aim is to do the same actions with hand gestures seen by a webcam. My module, mouse control, safety and testing, is one of the parts needed to make this work.

## 3. My module
My module turns a recognised gesture and hand position into a mouse action using PyAutoGUI. It also covers safety and testing.

## 4. My goals
1. Map the hand position to the screen.
2. Smooth the cursor movement.
3. Perform click, scroll and drag actions.
4. Keep the fail-safe on and release buttons when tracking stops.

## 5. Input and output of my module
- Input: Gesture name and hand position
- Output: Cursor movement, clicks, scrolling and dragging

## 6. Limitations I may face
- A shaky hand makes small targets hard to select.
- Screens of different sizes need different sensitivity.
- Real mouse behaviour must also be checked by hand, not only with mocks.

## 7. My next step
Write the coordinate mapping function and its tests.
