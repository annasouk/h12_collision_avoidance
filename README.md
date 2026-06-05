Collision avoidance controller for h12 arm written in Python that utilizes rclpy

# Algorithm

- Voxelize proximity sensor pointcloud 
- Publish voxel map(?) 
- Determine obstacle locations based on voxel representation
- Subscribe to h12 joint_states
- Calculate future robot joint angles based on distance to obstacles
- Publish commands to H12 (with safety on)

Math based on Caleb's paper: 
https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9636130

Original ROS1 HIRO collision avoidance
https://github.com/HIRO-group/hiro_collision_avoidance/blob/self-cap/src/HIROAvoidance.cpp 
