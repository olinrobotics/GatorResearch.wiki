To view the robot URDF: 

Make sure you have joint_state_publisher and robot_state_publisher packages installed. Find the Gator_Description package and navigate to: Gator_Description > src > launch > display.launch. Open the launch file and edit the robot description provided under param name="robot_description" to be the appropriate file path for where your URDF file is located and also edit the rviz file path to be where the rviz file is located. If it gives you trouble, you should be able to comment out the rviz file path line and launch rviz manually.


Once done, run the following command:

    roslaunch gator_description display.launch

You should see an image of the gator!

