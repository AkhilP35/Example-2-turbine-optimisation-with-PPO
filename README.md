# Example-2-turbine-optimisation-with-PPO

This code implements a reinforcement learning system that uses Proximal Policy Optimisation (PPO) to control a 2-turbine wind farm simulation. The goal is to learn optimal yaw angle adjustments to maximise total power output.

The system trains an AI agent to control wind turbine yaw angles (the direction turbines face) by:

* Interfacing Python with MATLAB: Python RL agent controls a MATLAB-based wind farm simulator (WFSim)
* Learning from experience: The agent tries different yaw angles, observes power output, and learns which settings produce more power
* Optimising control: Over thousands of simulation steps, it discovers how to position turbines to minimise wake interference and maximise energy capture

**Given to me by Yuhan Su to help me make a 3-turbine PPO algorithm and if time permits use algorithms like DDPG and Deep-Q**
