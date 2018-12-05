Welcome to the finalproject-jdr wiki!

# TODO: 
- [x] init buffers and local cache
- [x] Program::eventhandler -> detect mouse drag
- [x] Mouse.cpp 
    - [x] handleMouseDown()
    - [x] getMousePos()
- [x] setup shaders
- [x] particle auto-update with mouse info
- [x] render
- [x] update 

DEBUG 
- [x] testing particles data are auto-updated for each frame on CPU side 
- [x] pass camera matrix as uniform 
- [x] test data is actually passed to GPU
- [x] test gl draw procedure is correct. 
- [x] fix click is off when cam is not centered
- [x] color 
- [x] slow down resistance
- [x] why it went crazy on long click? 

# Analysis

## Animation
Particle movement is caused by gravitational force, the stronger the force the darker the color of its appearance. 

- Click generates a force onto surrounding particles and leaving those particles with an initial speed the same as mouse moving speed;
- Particle color is determined by the acceleration speed. 
- Acceleration is caused by gravitational force to the mouse. i.e. The closer a particle to the mouse(when clicked down) position, the bigger its acceleration. 
    - If the click holds, each particle's the acceleration vector (in terms of both direction and magnitude) keeps changing towards the the pointer for every frame;  
        (e.g. new_acceleration = current_acceleration + new_gravitational_acceleration)
    - If mouse releases, the particle will slow down, due to a constant resistence force, to stationary. 

## Interactivity 
### Mouse 
| Control      | Description                                       |
| ------------ | ------------------------------------------------- |
| Scroll Wheel | Zoom In/Out                                       | 
| Click        | Applys gratational force to surrounding particles | 

### Keyboard 
| Control    | Description |
| ---------- | ----------- |
| Left⇧      | Zoom In     | 
| Left⌃      | Zoom Out    | 
| ←, ↑, →, ↓ | Move Around | 


# Implementation 

## Structs 
### 1. Particle 
| Particle          |
| ----------------- |
| vec2 acceleration |
| vec2 speed        |
| vec2 pos          |
### 2. MouseDown
| MouseDown |
| --------- |
| vec2 pos  |

## Globals/Constants
All constants are in constants.h file. 