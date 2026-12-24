# Milestone 1 (individual)

Project: Gesture-Controlled Virtual Mouse
Module: Project planning, repository and integration
Report date: 24-12-2026
Hours spent: 4

## 1. What I did in this milestone
- I studied the problem of controlling a computer without touching a mouse
- I compared the three project ideas on cost, hardware and difficulty
- I planned the project modules and how they connect
- I set up or managed the GitHub repository
- I set up Python 3.11 and a virtual environment
- I installed the libraries and checked that they import
- I drafted or reviewed the project description and goals
- I planned the work for the next milestone

## 2. The problem from my module's side
A physical mouse needs contact and manual operation. Our aim is to do the same actions with hand gestures seen by a webcam. My module, project planning, repository and integration, is one of the parts needed to make this work.

## 3. My module
My module joins the other parts into one application. It starts the webcam, passes each frame for hand tracking and gesture recognition, sends the result to mouse control, and handles start, pause, resume and exit.

## 4. My goals
1. Keep the code in separate, easy to understand modules.
2. Connect tracking, gestures and mouse control in one main loop.
3. Release the webcam and mouse buttons properly on exit.
4. Keep the documentation and repository up to date.

## 5. Input and output of my module
- Input: Camera frames, detected gestures and user commands
- Output: A running application that the user can start, pause and stop safely

## 6. Limitations I may face
- Integration depends on every module being ready.
- Different laptops may have different library versions.
- A slow step in one module can slow the whole application.

## 7. My next step
Define how the modules pass data to each other and prepare the main program structure.
