The platform currently includes seven implemented problem domains: **RoboStrike**, **Soccer**, **Collector**, **BombClash**, **DodgeBall**, **Pong**, and **BoxTact**. These domains provide a mix of single-agent and multi-agent environments, allowing for diverse agent interactions and challenges. Each agent within these environments can be controlled using different types of controllers. The AI Controller supports various decision-making models, including **custom scripts**, **Behavior Trees (BTs)**, **Neural Networks (NNs)**, and **Finite State Machines (FSMs)**. Additionally, the Manual Controller allows for direct user input, functioning as a custom script that processes player commands and updates the agent’s ActionBuffer accordingly. This flexible control system enables both autonomous AI-driven gameplay and human-in-the-loop experimentation.

## RoboStrike Problem Domain
[**RoboStrike**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/Robostrike-Problem-Domain) is a **multi-agent** combat simulation where agents are represented as tanks and placed in a strategic battle arena. Agents must navigate obstacles, track opponents, and use efficient attack and evasion strategies to survive and eliminate opponents.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/robostrikeProblemDomain/robostrike_problem_domain_main.png?raw=true" alt="Robostrike" width="600"/></center>


## Soccer Problem Domain
[**Soccer**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/Soccer-problem-domain): A **multi-agent** soccer environment where agents compete to score goals by strategically positioning themselves, passing, and shooting. The challenge lies in teamwork, spatial awareness, and decision-making under dynamic conditions.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/soccerProblemDomain/soccer_problem_domain_main.png?raw=true" alt="Soccer" width="600"/></center>

## Collector Problem Domain
[**Collector**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/Collector-Problem-Domain) is a **single-agent** environment where agents navigate a map to collect scattered resources while avoiding obstacles. The goal is to optimize movement efficiency and maximize resource collection within a given time frame.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/collectorProblemDomain/collector_problem_domain_main.png?raw=true" alt="Collector" width="600"/></center>

## BombClash Problem Domain
[**BombClash**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/BombClash-Problem-Domain) is a **multi-agent** environment inspired by the classic Bomberman game, where agents strategically place bombs to destroy obstacles and eliminate opponents while avoiding explosions. Success requires careful planning, opponent prediction, and tactical movement.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/bombClashProblemDomain/bombClash_problem_domain_main.png?raw=true" alt="BombClash" width="600"/></center>

## DodgeBall Problem Domain
[**DodgeBall**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/DodgeBall-Problem-Domain) is a **multi-agent** environment, where agents try to eliminate opponents by throwing balls at them while dodging incoming throws.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/dodgeballProblemDomain/dodgeball_problem_domain_main.png" alt="DodgeBall" width="600"/></center>

## Pong Problem Domain
[**Pong**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/Pong-Problem-Domain) is a **multi-agent** environment, where players control paddles on opposite sides of the screen, bouncing a ball back and forth in a test of reflexes, timing, and precision to score points against their opponent.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/pongProblemDomain/pong_problem_domain_main.png" alt="Pong" width="600"/></center>

## BoxTact Problem Domain
[**BoxTact**](https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/wiki/BoxTact-Problem-Domain) is an environment inspired by the classic Sokoban puzzle game, where players navigate a maze-like grid, strategically pushing boxes onto designated targets while planning each move carefully to avoid getting trapped.

<center><img src="https://github.com/UM-LPM/GeneralTrainingEnvironmentForMAS/blob/main/docs/images/boxtactProblemDomain/boxtact_problem_domain_main.png" alt="BoxTact" width="600"/></center>