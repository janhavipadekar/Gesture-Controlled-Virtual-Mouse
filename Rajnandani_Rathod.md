# Milestone 1 (individual)

Project: Gesture-Controlled Virtual Mouse
Module: Gesture recognition
Report date: 24-12-2026
Hours spent: 4

## 1. What I did in this milestone
- I studied how distance between fingertips can show a pinch
- I suggested a gesture for cursor movement
- I suggested gestures for left click and right click
- I suggested gestures for scrolling and drag and drop
- I noted how accidental or repeated clicks can be avoided
- I planned my gesture work for the next milestone

## 2. The problem from my module's side
A physical mouse needs contact and manual operation. Our aim is to do the same actions with hand gestures seen by a webcam. My module, gesture recognition, is one of the parts needed to make this work.

## 3. My module
My module reads the hand landmark positions and decides which gesture the user is making. Each gesture is matched to one mouse action.

## 4. My goals
1. Detect which fingers are raised.
2. Give every mouse action its own clear gesture.
3. Accept a gesture only when it stays steady.
4. Add a cooldown so one gesture does not click many times.

## 5. Input and output of my module
- Input: Hand landmark positions
- Output: The name of the recognised gesture

## 6. Limitations I may face
- Similar hand shapes can be confused.
- Different hand sizes and distances from the camera affect thresholds.
- Users need a little practice to learn the gestures.

## 7. My next step
List the gestures and write the first finger detection logic.
