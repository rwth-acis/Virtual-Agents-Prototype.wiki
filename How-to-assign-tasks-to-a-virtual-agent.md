# Preparation
1. Create an AgentController GameObject in the scene.
2. Create an AgentController script and assign it to the AgentController GameObject.
3. Create a SerializeField Agent attribute in the AgentController script and assign the agent you created (the proxy object) to it in the Inspector.
# Task management
The Agent class provides numerous methods for assigning tasks to the agent. For instance, you can use the following shortcut functions:
## Movement
* WalkTo(GameObject destinationObject, bool force = false)
* WalkTo(Vector3 destinationCoordinates, bool force = false)
* RunTo(GameObject destinationObject, bool force = false)
* RunTo(Vector3 destinationCoordinates, bool force = false)
## Animation
* PlayAnimation(string animationName, bool force = false)
Make sure that the respective animation is available and correctly set up in your agent's Animator.
## Waiting
* WaitForSeconds(float secondsWaiting, bool force = false)

Alternatively, you can create IAgentTask tasks using the constructors in the agent task classes provided in the VirtualAgentsFramework.AgentTasks namespace. Then, you can use the methods ScheduleTask(IAgentTask task) and ExecuteTask(IAgentTask task) from the Agent class in order to assign the tasks to the agent.