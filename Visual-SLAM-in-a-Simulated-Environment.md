Open three terminals and execute the following commands to launch Gazebo warehouse world simulation, visual SLAM, rviz, rtabmapviz, and teleoperation:
```bash
$ roslaunch ackermann_vehicle_gazebo ackermann_vehicle.launch world:=warehouse
```
```bash
$ roslaunch visual_odometry sim_vslam.launch
```
```bash
$ rosrun ackermann_drive_teleop keyop.py 1 1 /ackermann_vehicle/ackermann_cmd
```
The robot will simultaneously track its position using visual odometry and create a map of its environment through 3D registration of Pointclouds. At the same time it will use Bundle Adjustment and Loop Closure Detection optimize its position and subsequent map.  

Rviz will again display the robot model, the estimated trajectory and the trajectory ground truth, as well as a pointcloud map.  

You can also run visual slam on the gazebo_stereo_camera.bag dataset that was mentioned in the previous exercise.  

![sim_slam1.png](https://github.com/Kapernikov/tech-session-visual-odometry/blob/master/media/sim_slam1.png)

Rtabmapviz will display:
- upper-left widget: current map graph node frame with all detected features
- mid-left widget: loop closure hypothesis frame with
  - black fore/background: no loop closure detected
  - green background: loop closure hypothesis accepted
  - red background: loop closure hypothesis rejected
- lower-left widget: current stereo odometry frame with detected features
  - Blue = features found in previous frame
  - Red = features found in the dictionary
  - Green = new features
  - Yellow = repeating new features in same image frame
  - Pink = features found in the two images

![sim_slam2.png](https://github.com/Kapernikov/tech-session-visual-odometry/blob/master/media/sim_slam2.png)