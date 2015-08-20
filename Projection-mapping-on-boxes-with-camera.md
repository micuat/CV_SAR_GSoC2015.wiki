This tutorial explains how to map quad textures on planar surfaces using a webcam and a projector.

1. Stack some boxes.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/box2.jpg)

2. Open a calibration window by selecting *Window* -> *Calibration*.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/menu2.jpg)

3. Fill device ID and other parameters. Uncheck *Use Kinect*:
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/captureNoKinect2.jpg)

4. Press *Start Scanning*:  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/structured2.jpg)

3. Import `projectorImage.png` to Unity.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/imagePlane2.jpg)

4. Place a HomographyPlane, make them transparent and drag the corners to align to the physical object.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/transparentPlane2.jpg)

5. Map texture.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/texturedPlane2.jpg)

6. Done!  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/projectedPlane2.jpg)
