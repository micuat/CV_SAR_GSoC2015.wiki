[Structured light](#structured-light)  
[Mesh generation](#mesh-generation)  
[Unity3D projection mapping](#unity3d-projection-mapping)


Structured light
--------

1. Open a calibration window by selecting *Window* -> *Calibration*.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/menu2.jpg)

2. Fill device ID and other parameters. Check *Use Kinect*:  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/captureKinect2.jpg)

3. Press *Start Scanning*.

2. Wait until windows show up.

2. Move *pattern* window to the projector screen, and press **f** key to make it fullscreen. If needed, press **w** to return to a window.

3. Place the depth camera in front of the projection target. See *camera* window to make sure that the projected lines are distinguishable on the screen. Also make sure that the target appears to be gray (not black) on the *depth* window.

4. Once the depth camera is placed, do not move it throughout the rest of the instructions.

5. Press space key to start structured lighting. Once started, wait until other windows shows up.

6. See *correspondenceX* and *correspondenceY* windows. If the target object appeared as red/black, proceed to the Segmentation and UV mapping. If not, there are problems with lighting (room lighting and structured light intensity) or the target surface is too glossy.

7. Hit any key to close the app.

Mesh generation
--------

1. Press *Start Meshing*:  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/captureKinect2.jpg)

2. Wait until windows show up.

2. *clusterN* windows represent planes. *mesh_N_M* windows represent other objects (including the target object). 3D meshes are saved as *mesh_N_M.obj*.

3. Hit any key to close the app.

Unity3D projection mapping
--------

1. Open the Unity3D project and load *mapping.scene*.

2. Copy the 3D mesh file to the *Assets* folder.

3. Drag the 3D mesh file to the Hierarchy tab. Then, expand the *mesh_N_M* tree to reveal *default* GameObject.

4. Run the project.  
    ![](http://cim.mcgill.ca/~nhieda/upload/GSoC/projected2.jpg)
