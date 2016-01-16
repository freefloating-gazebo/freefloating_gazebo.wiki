This page details how to create a new underwater vehicle-manipulator (with or without joints) and how is the control done.
We begin by some considerations about using UWSim or not for the rendering.

# Using UWSim or Gazebo for the rendering

In this package, UWSim is optionnal and may be used for the visual rendering instead of the Gazebo gui.

When not using UWSim, the objects (robots, terrain , other objects) have to be spawned in a classical fashion in Gazebo, typically with a launch file calling the gazebo_ros/spawn_model node.

To use both UWSim for the rendering and Gazebo for the dynamics, the main file is usually the scene xlm file that is used by UWSim. In this case the Gazebo spawner can be automatically generated if needed, as UWSim and Gazebo do not use the same file path convention.
The UWSim launch file should then be written first, then a script can be called with:

    rosrun freefloating_gazebo uwsim_scene_to_gazebo_spawner.py <uwsim launchfile>

It will then generate a gazebo_spawner.launch that will spawn the objects at the same poses in Gazebo. 

Gazebo will publish the ground truth odometry of all moving objects in their state topic, and the UWSim scene xml should subscribe to the same topics in order to have the positions updated.

# Launching the dynamic simulation in Gazebo

Basic hydrodynamics are handled through a world plugin that should be loaded in Gazebo. The world file is freefloating_gazebo/world/underwater.world and will then simulate buoyancy and hydrodynamic damping forces for the links that are defined with such properties.

# Building a underwater robot from scratch



# Building an underwater AUV from scratch

