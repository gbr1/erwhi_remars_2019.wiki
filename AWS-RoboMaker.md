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

![Screen Shot 2019-05-23 at 01 40 15](https://user-images.githubusercontent.com/9216366/58215831-017bbc80-7cfc-11e9-83da-047d980b9a11.png)

 