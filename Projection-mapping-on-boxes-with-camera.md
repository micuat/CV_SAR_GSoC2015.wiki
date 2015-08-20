This tutorial explains how to map quad textures on planar surfaces using a webcam and a projector.

1. Stack some boxes.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/box2.jpg)

2. Open a calibration window by selecting *Window* -> *Calibration*.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/menu2.jpg)

3. Fill device ID and other parameters. Uncheck *Use Kinect*:  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/captureNoKinect2.jpg)

4. Press *Start Scanning*.

2. Move *pattern* window to the projector screen, and press **f** key to make it fullscreen. If needed, press **w** to return to a window.

3. Place the camera on a projector. See *camera* window to make sure that the projected lines are distinguishable on the screen.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/webcamMount2.jpg)

4. Once the camera is placed, do not move it throughout the rest of the instructions.

5. Press space key to start structured lighting. Once started, wait until other windows shows up.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/structured2.jpg)

6. See *correspondenceX* and *correspondenceY* windows. If the target object appeared as red/black, proceed to the Segmentation and UV mapping. If not, there are problems with lighting (room lighting and structured light intensity) or the target surface is too glossy.

7. Hit any key to close the app.

3. Import `projectorImage.png` to Unity.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/imagePlane2.jpg)

4. Place a HomographyPlane, make them transparent and drag the corners to align to the physical object.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/transparentPlane2.jpg)

5. Map texture.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/texturedPlane2.jpg)

6. Done!  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/projectedPlane2.jpg)
