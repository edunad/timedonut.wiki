# Controls 
```
WASD - Moves the camera
Mouse wheel - Zooms in / out
ESC - Opens the options menu
---
Use the mouse to drag objects
Q and E rotate the object being dragged
```

# Q&A
### What is the 0/? on the HUD
- `Your total moves / how many moves you can solve the puzzle`   
It then calculates your level rating based on that. You can go beyond / bellow the limit, it will not fail the level :)

### How do i reset the total moves?
- Sadly i did not implement a `undo` mechanic due to the lack of time, if you want a better score, you will have to press `Reset level` on the **options** menu (ESC)

### How does the black area work?
- The black area (`Anti-paradox`) zone prevents you from placing a object that you can control in that area. Only objects you do not control don't collide with it. This prevents you from interfering with the timeline events directly.

### My object keeps getting reset
- You are probably placing it on a invalid location, if the object is red (+ a weird glichy effect) you will not be able to place it on that location. Thus, resetting back to the previous location

### Duck-tape object isn't working
- `Duck-tape` acts differently from other objects, it needs to be attached to 2 objects and cannot be moved.
- You can attach the objects to the floor, or to other objects.
- Once attached, if you want to move those objects, you have to de-attach the tape first (by dragging it out). This was due to some problems with dragging attached objects

### How does the nail gun work?
- To activate the nail gun, simply drop an object on it. That object needs to have some momentum tough, it won't activate the nail gun if just placed on top
- The nail gun can cut ropes, it will attach the nail to the first rope it touches.

### My screen keeps getting pink on a certain level
- Someone deactivated the ventilation, thus killing the target with toxic jelly fumes.
- Locate a button / pressure pad to activate the ventilation 
