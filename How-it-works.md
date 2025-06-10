Welcome to the RobotNavAutonomous wiki!
On this page, we give you a schematic representation of the communication between the entities in our project.
## First Task
The image below represents the exchange between the Unity node and the AgentDistanceNode.
We refer to this communication as “First Task” because it is the first communication that occurs when the application starts.

<img width="779" alt="Screenshot 2025-06-10 alle 18 57 42" src="https://github.com/user-attachments/assets/7cc446d7-9747-4ce6-9ab9-6a1335b8530c" />

This communication is used to associate the robot, in the environment, with a target. 
When the robot (navMeshAgent) receives the target, it starts moving in the direction of the target.
Once it reaches the target, it takes the target and carries it to the nearest basecamp. 

## Second Task
The second task starts when the robots leave their target at the basecamp. The robots (navMeshAgent Node) tell the other robots their position and distance to the remaining targets in the environment. The agent with the shortest distance to a target restarts at basecamp to pick up that target.

<img width="743" alt="Screenshot 2025-06-10 alle 19 01 12" src="https://github.com/user-attachments/assets/88d26081-368f-466b-8e94-bf05514cfbf7" />

## Low-level view of message exchange
This section shows in detail what the message exchanges are during the activities.

<img width="791" alt="Screenshot 2025-06-10 alle 18 51 14" src="https://github.com/user-attachments/assets/7b77e490-4692-4fa7-b2a9-5261f8808039" />


<img width="759" alt="Screenshot 2025-06-10 alle 18 55 14" src="https://github.com/user-attachments/assets/5268c787-af4b-4618-97ae-dc6644fccb8e" />
