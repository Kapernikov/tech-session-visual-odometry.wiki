Execute the following command in a terminal to launch a car-like robot and the checkerboard world in the Gazebo Robot Simulator. With this setup you will calibrate the simulated stereo camera of the robot to fix radial and tangential distortions, as well as rectify the two cameras:
```bash
$ roslaunch ackermann_vehicle_gazebo ackermann_vehicle.launch world:=checkerboard
```
![](https://github.com/Kapernikov/tech-session-visual-odometry/blob/master/media/sim_calib1.png)


- Move the checkerboard around inside the field of view of both cameras until CALIBRATE lights up
- Press CALIBRATE and wait a few minutes
- Press SAVE to store calibrationdata.tar.gz in /tmp
- Finally, extract the files left.yaml and right.yaml and put them in calibration directory as shown below:
```bash
$ cd ~/.ros/stereo_calibration
$ tar -zxvf /tmp/calibrationdata.tar.gz left.yaml right.yaml 
```
![](https://github.com/Kapernikov/tech-session-visual-odometry/blob/master/media/sim_calib2.png)
![](https://github.com/Kapernikov/tech-session-visual-odometry/blob/master/media/sim_calib3.png)

If you have trouble doing the calibration, simply download an existing [calibration](https://drive.google.com/file/d/10zwKG8EFV-pUYp-2Kn94XtjD4HJr5KFE/view?usp=sharing), extract and  copy left.yaml and right.yaml to /path/to/tech-session-visual-odometry/stereo_calibration and move on to the next exercises.