# Milestone 1 (individual)

Project: Gesture-Controlled Virtual Mouse
Module: Webcam and hand tracking
Report date: 24-12-2026
Hours spent: 4

## 1. What I did in this milestone
- I studied why touch-free control is useful
- I studied how OpenCV captures webcam video
- I studied how MediaPipe detects a hand
- I studied the 21 hand landmarks and the fingertip points
- I ran a webcam or hand detection trial on my laptop
- I noted how lighting and background affect tracking
- I noted what should happen when the hand leaves the frame
- I planned my tracking work for the next milestone

## 2. The problem from my module's side
A physical mouse needs contact and manual operation. Our aim is to do the same actions with hand gestures seen by a webcam. My module, webcam and hand tracking, is one of the parts needed to make this work.

## 3. My module
My module reads live video from the webcam using OpenCV and finds the hand using MediaPipe. It gives the positions of 21 hand landmarks to the rest of the application.

## 4. My goals
1. Open the webcam and show live video.
2. Detect one hand in real time.
3. Return landmark positions for every frame.
4. Handle a missing hand without errors.

## 5. Input and output of my module
- Input: Live webcam frames
- Output: Hand landmark positions, or a signal that no hand was found

## 6. Limitations I may face
- Low light or a busy background reduces accuracy.
- Fast movement can blur the hand.
- Fingers hidden behind each other may be placed wrongly.

## 7. My next step
Capture webcam video and draw the detected landmarks on the screen.
