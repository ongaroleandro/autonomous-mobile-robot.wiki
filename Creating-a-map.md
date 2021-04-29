To create a map we need to bring everything together. We will start `rosserial_arduino`, `teleop-twist-keyboard`, `foobar.py` (which is our OdometryHandler), `freenect`, `depthimage_to_laserscan`, a static tf broadcaster from `base_link` to `camera_link` and finally `gmapping`.

This will be done in a launch file named `ETbot.launch`

```xml
<launch>
  <include file="$(find freenect_launch)/launch/examples/freenect-registered-xyzrgb.launch"> 
  </include>

  <include file="$(find testing)/src/gmapping.launch"> </include>
  <node pkg="rosserial_arduino" type="serial_node.py" name="serial_arduino" output="screen">
    <param name="port" value="/dev/ttyACM0" />
    <param name="baud" value="115200" />
  </node>
  
  <arg name="depth_registration" default="false"/>
  <node pkg="depthimage_to_laserscan" name="depthimage_to_laserscan" type="depthimage_to_laserscan" args="$(arg depth_registration)" output="screen">
	<remap from="image" to="camera/depth_registered/image_raw" />
	<remap from="image" to="camera/depth/image_raw" unless="$(arg depth_registration)" />
	<remap from="scan" to="depth_scan" />
	<param name="output_frame_id" value="camera_depth_frame" />
	<param name="range_min" value="0.45" />
   </node>
  
   <node pkg="tf2_ros" type="static_transform_publisher" name="link1_broadcaster" args="0 0 0.19 0 0 0 base_link camera_link" output="screen"/>

   <node pkg="teleop_twist_keyboard" type="teleop_twist_keyboard.py" name="teleop_twist_keyboard"/>

</launch>
```
## gmapping
The map will be created with gmapping. gmapping has its own launch file.
```xml
<launch> 
  <arg name="scan_topic" default="depth_scan" /> 
 
<!-- Defining parameters for slam_gmapping node --> 
 
  <node pkg="gmapping" type="slam_gmapping" name="slam_gmapping" output="screen"> 
    <param name="base_frame" value="base_link"/> 
    <param name="odom_frame" value="odom"/> 
    <param name="map_update_interval" value="5.0"/> 
    <param name="maxUrange" value="4.8"/> 
    <param name="maxRange" value="5.2"/> 
    <param name="sigma" value="0.05"/> 
    <param name="kernelSize" value="1"/> 
    <param name="lstep" value="0.05"/> 
    <param name="astep" value="0.05"/> 
    <param name="iterations" value="5"/> 
    <param name="lsigma" value="0.075"/> 
    <param name="ogain" value="3.0"/> 
    <param name="lskip" value="0"/> 
    <param name="minimumScore" value="100"/> 
    <param name="srr" value="0.01"/> 
    <param name="srt" value="0.02"/> 
    <param name="str" value="0.01"/> 
    <param name="stt" value="0.02"/> 
    <param name="linearUpdate" value="0.5"/> 
    <param name="angularUpdate" value="0.436"/> 
    <param name="temporalUpdate" value="-1.0"/> 
    <param name="resampleThreshold" value="0.5"/> 
    <param name="particles" value="80"/> 
  
    <param name="xmin" value="-5.0"/> 
    <param name="ymin" value="-5.0"/> 
    <param name="xmax" value="5.0"/> 
    <param name="ymax" value="5.0"/> 
 
    <param name="delta" value="0.05"/> 
    <param name="llsamplerange" value="0.01"/> 
    <param name="llsamplestep" value="0.01"/> 
    <param name="lasamplerange" value="0.005"/> 
    <param name="lasamplestep" value="0.005"/> 
    <remap from="scan" to="$(arg scan_topic)"/> 
  </node> 
 
</launch> 
```

## Saving a map
We can save a map by entering `rosrun map_server map_saver -f mymap` in a new terminal window.

_source: [map_server on the ROS wiki](http://wiki.ros.org/map_server?distro=noetic#map_saver)_