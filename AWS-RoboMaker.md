You need to remove all stuffs that use ros_openvino due difficulties on compiling.
<br>
Then you just need to use a standard Gazebo.<br>
<br>
On Rviz, set:
- **MapCloud**: /rtabmap/mapData _(suggested alpha 0.3)_
- **Map**: /rtabmap/gridmap
- **RobotModel**
- **Path**: /move_base/TebLocalPlannerROS/local_plan

<br>
You should watch something like this:<br>
![Screen Shot 2019-05-23 at 01 27 07](https://user-images.githubusercontent.com/9216366/58215773-c37e9880-7cfb-11e9-95ee-337f9c251e03.png)

 