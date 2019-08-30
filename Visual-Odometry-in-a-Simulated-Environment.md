Open three terminals and execute the following commands to launch Gazebo warehouse world simulation, stereo visual odometry with rviz, and teleoperation:
```bash
$ roslaunch ackermann_vehicle_gazebo ackermann_vehicle.launch world:=warehouse
```
```bash
$ roslaunch visual_odometry sim_stereo_vo.launch
```
```bash
$ rosrun ackermann_drive_teleop keyop.py 1 1 /ackermann_vehicle/ackermann_cmd 
```
Now with the teleoperation terminal active, you can use:
- up/down: adjust linear speed (m/s)
- left /right: adjust the steering angle (rads) of the front wheels
- space: break/reset the linear speed
- tab: reset the steering angle of the front wheels  

The robot will track its position using stereo visual odometry from the RTAB-Map library, which will be displayed in Rviz along with the robot model, the estimated trajectory in red and the trajectory ground truth in green. Play around with it, do a lap and observe the results and most importantly the divergence between actual and estimated trajectories.  

If the simulation is too slow in docker or VM, you can use a recorded dataset for this exercise. Download the gazebo_stereo_camera.bag from google drive and put it in /path/to/tech-session-visual-odometry/datasets/gazebo. Then execute the following:
```bash
$ roslaunch visual_odometry sim_stereo_vo.launch play_bag:=true play_bag_file:=datasets/gazebo/gazebo_stereo_camera.bag
```
![vo_sim.png](https://github.com/Kapernikov/tech-session-visual-odometry/blob/master/media/vo_sim.png)