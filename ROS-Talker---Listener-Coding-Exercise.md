## ROS Filesystem
- **package:** software organization unit of ROS code - contains libraries, executables, scripts, launch files, configuration files, datasets etc.
- **metapackage:** special package that represents a group of related packages
- **package manifest (package.xml):** contains metadata about a package (eg. name, version, license, author, maintainer, dependencies, exports)
- **cmake file (CMakeLists.txt):** CMake build system input - describes how to build the code and where to install it
- **repository:** a collection of packages (>=1) that are grouped together, share a version number and are released together
- **catkin:** official build system of ROS - combines cmake macros and python scripts for additional functionality (eg. automatic package detection, multi-package building)

## ROSbash
Rosbash: Assorted shell commands for using ros with bash + tab completion
Rosbash Commands:
- roscd: go to directory starting with package name (package must have been built and ~/catkin_ws/devel/setup.bash or setup.zsh file must be sourced again) eg.
```bash
$ roscd talker_listener_exercise/src
```
- rosls: list files of a ROS package eg.
```bash
$ rosls talker_listener_exercise
```
- rosed: edit a file in a package (will use default vim editor) eg.
```bash
$ rosed talker_listener_exercise listener_node.py
```
- roscp: copy a file from a ROS package eg.
```bash
$ roscp talker_listener_exercise/listener_node.py ~/Desktop
```
- rosrun: run a built ros node eg.
```bash
$ rosrun talker_listener_exercise/listener_node(.py)
```
- roslaunch: launch a ROS launch file (launches multiple nodes) eg.
```bash
$ roslaunch talker_listener_exercise talker_listener.launch
```

## Talker-Listener Exercise
Goal: Create 2 ROS nodes in C++ or Python (a talker & a listener)
- The corresponding ROS tutorials for C++ and Python can serve as reference
- The talker node will repeatedly publish a simple string message on /awesome_topic
- The listener node will subscribe to /awesome_topic and print to the console all messages that come through
- For convenience a talker_listener_exercise ROS package has been provided. So simply edit and extend the C++/Python talker and listener files at /home/kapernikov/catkin_ws/src/tech-session-visual-odometry/talker_listener_exercise


## Build and run the application
1. Compile your code using the following command from anywhere inside catkin_ws
```bash
$ catkin build talker_listener_exercise
```
2. Launch the ROS master node, parameter server, and output logging node
```bash
$ roscore
```
3. Run the talker and listener nodes using the format:
```bash
$ rosrun <package_name> <node name>        # for c++
$ rosrun <package_name> <node_name>.py  # for python
```
4. Then extend the launcher talker_listener_exercise/launch/talker_listener.launch to run both nodes at the same time using the following format:
```xml
<launch>
	<node name=”node_instance_name1” pkg=”<package_name1>” type=”<node_type1>” output=”screen” />
	…
	<node name=”node_instance_nameN” pkg=”<package_nameN>” type=”<node_typeN>” output=”screen” />
</launch>
```

## Show info about the application
Node info
- You can list the nodes that are running with
```bash
$ rosnode list
```
- You can see info about a node (eg. subscribers, publishers) with
```bash
$ rosnode info -q <node_name>
```

Topic Info
- You can check if the desired topic exists using
```bash
$ rostopic list
```
- You can see info about the topic (eg. publisher and subscriber, message type)
```bash
$ rostopic info <topic_name>
```
- You can print the messages posted in the topic using
```bash
$ rostopic echo <topic_name>
```
- You can print the frequency of posted messages on the topic using
```bash
$ rostopic hz <topic_name>
```