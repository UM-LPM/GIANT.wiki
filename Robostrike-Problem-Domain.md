The **Robostrike problem domain** is a dynamic, **multi-agent** environment where robots compete in a combat environment. Agents, in the form of robots, are equipped with various abilities like shooting, moving, and interacting with the environment. The **goal** is to destroy enemy robots while avoiding damage from opponents and environmental hazards. This problem domain is ideal for evaluating agents that need to exhibit strategic thinking, resource management, and tactical combat decision-making in a real-time environment.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_main.png?raw=true" alt="Robostrike" width="600"/></center>

## Objective
The primary objective for agents in the Robostrike domain is to survive and defeat enemy robots by managing their health, ammunition, and positioning in the arena. Agents should aim to be the last one standing while strategically using their resources to eliminate opponents. The problem domain tests agents' ability to prioritize survival, make tactical decisions under pressure, and react quickly to changing circumstances.

## Environment Details
The Robostrike environment consists of a battlefield where agents (tanks) compete in combat. Core elements that compose the environment are described bellow.

### Environment
The combat environment is a bounded 2D space where agents can move, hide, and interact. The layout may include obstacles that provide strategic positioning advantages. Agents can only move within the designated **green surface**, which defines the battle arena. The environment is divided into different sectors, which track the agent’s exploration progress.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_environment.png?raw=true" alt="Robostrike" width="400"/></center>

### Agent
The simulation consists of two opposing **agents (tanks)**, each tasked with destroying the opponent as many times as possible. Additional scenarios, such as **1 vs. X** tank battles, can be configured if needed. Each agent has a **status bar** displaying its health, ammunition, and shield levels. If an agent's health reaches zero, it is destroyed and subsequently respawned at either a predefined starting position or a random location.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_agent.png?raw=true" alt="Robostrike" width="200"/>
	<img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_agent_stats.png?raw=true" alt="Robostrike" width="200"/>
	</center>

#### Projectiles
When an agent picks up an **ammo power-up**, it gains the ability to fire projectiles. Each projectile is automatically destroyed after a set duration. If a projectile successfully hits an opponent, the agent responsible for the shot is rewarded.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_missile.png?raw=true" alt="Robostrike" width="100"/></center>

#### Environment Perception
Agents perceives their surroundings using a **Ray Perception Sensor**. During configuration, a specific number of rays and their respective angles are defined. Basic raycasting can be replaced with **spherical rays**, which emit in a predefined direction. If a ray intersects with a detectable object (ray color is set to green), it returns information regarding the object and additional detection details. If no object is detected, the ray perception sensor returns an empty result. Rays can detect other agents, power-ups, missiles, obstacles and walls.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_object_detection.png?raw=true" alt="Robostrike" width="400"/></center>

### Power-ups
There are three types of **power-ups** available for agents to collect, each replenishing a different attribute: **health**, **ammunition**, or **shield**. The number of power-ups present in the environment is configurable via the settings file. When a power-up is collected, it respawns at a new random location within the environment.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_ammo.png?raw=true" alt="Robostrike" width="100"/>
	<img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_health.png?raw=true" alt="Robostrike" width="100"/>
	<img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_shield.png?raw=true" alt="Robostrike" width="100"/>
	</center>

## Fitness Evaluation
Fitness evaluation in the Robostrike problem domain is designed to measure the success of an agent in achieving its objectives, focusing on strategic behavior and combat performance. Here are some key fitness components:

- **RobotsKilled**: A significant reward is given for successfully eliminating enemy robots, rewarding combat effectiveness.
- Survival: A major fitness component is survival, with agents receiving a large bonus for being the last robot alive.
- **DamageTaken**: A penalty is applied for taking damage, encouraging robots to avoid unnecessary risks and be more strategic in their movements.
- **AmmoManagement**: A penalty or reward can be given based on how well the robot manages its ammo, encouraging resource conservation.
- **HealthManagement**: A penalty is applied for losing health quickly, promoting careful positioning and evasion.
- **ArenaControl**: A reward for controlling central or strategic areas of the arena, where robots can have better control over the combat.
- **PowerUpCollection**: A small reward for collecting power-ups, promoting resource gathering and enhancing robot capabilities.