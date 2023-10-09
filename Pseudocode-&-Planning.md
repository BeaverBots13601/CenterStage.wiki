Pseudocode:
```
   backboardLocation = scan for location backboard
   aprilLocation = scan for location of april tag
   propLocation = scan for prop location
    
   locateLocations
          scan for location of backboards?
          scan for location of apriltag{left,middle,right}
   pixelPlacement
          find - propLocation
          go to - propLocation (mover forward 1.5 feet)
               if  propLocation = left
                         rotate -90
                         move 0.5 - 0.2 feet (forward)
               if propLocation = center (move 0.5-0.2 foot forward)
                         move 0.5-0.2 foot (forward)
               if propLocation = right -
                         rotate 90
                         move 0.5-0.2 foot (forward)
          arm.releasePixel          (adds 20 points)
    backboardPixel
          rotate 90/-90 degrees to be toward backboard
          move 6 or 2 ft forward depending on start position
          make sure we will not hit another robot
          move right/left 1 ft to find the closest apriltag
          go to - backboardLocation
                 if aprilLocation = left
                    rotate (-x) go to left
                 if else aprilLocation = right
                     rotate (x) go to right
                 else
                     move (forward)
          release.pixel - at aprilLocation
          (adds 10 points (if falls into proper location without bounce))
    endOfAuto
          park - in backboardLocation
          (adds 10 points)
```

field map

![Screenshot 2023-10-04 4 48 09 PM](https://github.com/BeaverBots13601/CenterStage/assets/146041509/a8f7c556-cb82-45bc-bb0c-306449180281)
