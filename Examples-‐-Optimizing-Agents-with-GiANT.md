This page demonstrates how to use the GiANT platform to optimize agent behaviors in both:
- **Single-agent environments** (Collector problem domain)
- **Multi-agent competitive environments** (RoboStrike problem domain)

The examples illustrate the full workflow: configuration definition, execution of the evolutionary process using EARS, and inspection of results. Both examples demonstrate how the platform can be utilized to optimize Behavior Trees using Genetic Programming.

Before proceeding, either:
- Follow the [platform setup guide](https://github.com/UM-LPM/GIANT/wiki/Platform-Setup-(Developer)) to set up the GIANT platform as a developer, or 
- Download the latest release of the GIANT platform from the [GIANT Releases page](https://github.com/UM-LPM/GIANT/releases) and download the latest release.

# Example: Collector (Single-Agent)
This example uses the [Collector problem domain](https://github.com/UM-LPM/GIANT/wiki/Collector-Problem-Domain). Collector is a single-agent environment where an agent navigates a bounded arena to collect scattered objects. This problem is designed to test an agent’s ability to efficiently explore the environment, optimize movement, and maximize the number of collected objects within a given time frame.

## Optimization process
### 1. Define the Configuration File

Create a JSON configuration file specifying:

- WebAPI and Unity communication endpoints  
- Output paths  
- Evolutionary algorithm parameters (`EARSConfiguration`)  
- Unity simulation parameters (`UnityConfiguration`)  

Example configuration:

> ```json
> {
>     "CoordinatorURI": "http://localhost:4000/", // URI where the GIANT coordinator service listens
>     "EvalEnvInstanceURIs": "http://localhost:4444/, http://localhost:4445/, http://localhost:4446/", // URIs of simulation environment instances for evaluation
>     "DestinationFilePath": "...\\Collector\\", // Directory where individuals will be stored
>     "JsonBodyDestFilePath": "...\\jsonBody.json", // File path for storing JSON body of evaluation data
>     "ImagePath": "...\\images\\", // Directory to save images generated during experiments
>     "UnityGameFile": "GIANT.exe", // Name of the Unity executable for the simulation
>     "UnityExeLocation": "...\\Builds\\", // Folder where the Unity executable is located
>     "UnityConfigDestFilePath": "...\\conf.json", // File path where Unity configuration JSON is written
>     "MultiConfigurationPrograssDataFilePath": "...\\multiConfigurationPrograssData.ser", // Serialized file to store experiment
>     "ExecuteMasterTournaments": false, // Run master tournaments after experiments
>     "BuildConvergenceGraphs": false, // Generate convergence graphs after optimization
>     "ExecuteFinalMasterTournaments": false, // Run final master tournament on best solutions from all configurations and runs
>     "InitialSeed": 123456, // Base seed for random number generation
>     "SetInitialSeedForEachConfigurationRun": true, // Reset the seed for each configuration run
>     "Configurations": [
>         {
>             "Name": "Collector", // Name of the current configuration
>             "NumberOfReruns": 1, // How many times to rerun this configuration
>             "EARSConfiguration": {
>                 "AlgorithmType": 2, // Type of algorithm (DGP, EGP, PENGP)
>                 "ProblemType": 1, // Type of problem (Symbolic Regression Problem, Behavior Tree Problem)
>                 "ProblemName": "Collector", // Name of the problem
>                 "FitnessEvaluations": 2100, // Total number of fitness evaluations
>                 "Generations": 0, // Number of generations (0 if determined by fitness evaluations)
>                 "PopSize": 100, // Population size
>                 "CrossoverProb": 0.75, // Probability of crossover
>                 "MutationProb": 0.25, // Probability of mutation
>                 "NumOfTournaments": 2, // Tournament size for tournament selection
>                 "MinTreeDepth": 5, // Minimum depth of GP trees
>                 "MaxTreeStartDepth": 6, // Maximum depth when initializing trees
>                 "MaxTreeEndDepth": 10, // Maximum depth allowed for evolved trees
>                 "MaxTreeSize": 50, // Maximum number of nodes per tree
>                 "ElitismProb": 0.05, // Probability of preserving top individuals without modification
>                 "SeqSelNumOfChildren": 3, // Number of children produced by sequential selection
>                 "TargetGameObjectCount": 3, // Number of gameObjects in the simulation environment 
>                 "InitPopGeneratorMethod": "Random", // Method for generating initial population
>                 "Functions": "behaviour.tree.Sequencer,behaviour.tree.Selector,behaviour.tree.Inverter", // List of allowed GP function nodes
>                 "Terminals": "behaviour.tree.sensors.RayHitObject,behaviour.tree.movement.MoveForward,behaviour.tree.movement.Rotate", // List of terminal nodes
>                 "FeasibilityControlOperators": ["GPTreeExpansionOperator-{}", "GPDepthBasedTreePruningOperator-{}"], // Operators to control solution feasibility
>                 "BloatControlOperators": [], // Operators to prevent tree bloat
>                 "ProblemEvaluatorType": 1, // Type of problem evaluator (Simple, Complex)
>                 "LastEvalIndividualFitnessesRatingCompositionType": 0, // How fitness is aggregated across evaluations
>                 "HallOfFameSize": 0, // Hall of Fame size
>                 "RequiredEvalsCalcMethod": "POP_SIZE", // Method for calculating required evaluations
>                 "RequiredEvalsCalcMethodParams": {
>                     "EvalsPerMatch": 1 // Number of evaluations per match
>                 }
>             },
>             "EncapsulatedNodeDefinitions": [], // Definitions of custom encapsulated GP nodes
>             "UnityConfiguration": {
>                 "AutoStart": true, // Auto-start of Unity simulation
>                 "ProblemDomain": "Collector", // Simulation environment
>                 "CoordinatorURI": "http://localhost:4000/", // URI of coordinator Unity should connect to
>                 "IndividualsSourceJSON": "...\\Collector\\", // Path to JSON files with individuals for evaluation
>                 "IndividualsSourceSO": "Assets\\Resources\\SOs\\Collector", // Path to Unity ScriptableObjects containing individuals
>                 "ConvertSOToJSON": false, // Whether to convert ScriptableObjects to JSON automatically
>                 "StartCommunicatorURI": "http://localhost:4444/", // URI for Unity to start communication with
>                 "TimeScale": 15, // Time scale of the simulation
>                 "FixedTimeStep": 0.02, // Unity physics fixed timestep
>                 "RerunTimes": 1, // Number of times to rerun simulation
>                 "InitialSeed": 963852, // Seed for Unity simulation
>                 "Render": false, // Whether to render visuals
>                 "RandomSeedMode": 1, // Random seed selection mode
>                 "SimulationSteps": 3000, // Number of simulation steps per run
>                 "SimulationTime": 0, // Maximum simulation time (0 = is defined by SimulationSteps)
>                 "DebugCategories": [], // Categories of debug information to log
>                 "IncludeEncapsulatedNodesToFreqCount": false, // Whether to include encapsulated nodes in frequency count
>                 "EvaluatorType": 0, // Type of evaluator used by Unity (simple, competition-based, rating-based)
>                 "RatingSystemType": -1, // Type of rating system (0 = TrueSkil, 1 = Glicko2, 2 = Elo, -1 = none)
>                 "CreateNewTeamsEachRound": false, // Whether to generate new teams for each round
>                 "CompetitionOrganizationType": -1, // (0 = RoundRobin, 1 = SwissSystem, 2 = LastVsAll, 3 = SingleElimination, 4 = DoubleElimination, 5 = KRandomOpponents, 6 = SimilarStrengthOpponentSelection)
>                 "CompetitionRounds": -1, // Number of rounds in competition
>                 "TeamsPerMatch": 1, // Number of teams per match
>                 "TeamSize": 1, // Number of individuals per team
>                 "SwapCompetitionMatchTeams": false, // Swap teams during competitions
>                 "IncludedEnvironments": ["Base"], // Names of included environments
>                 "MaxSimultaneousEnvironments": 20, // Maximum number of environments running in parallel
>                 "IncludeNodeCallFrequencyCounts": false, // Count node calls during simulation
>                 "ProblemConfiguration": {
>                     "DecisionRequestInterval": 2, // Steps between AI decision requests
>                     "ArenaRadius": 18, // Radius of the arena
>                     "ArenaOffset": 0.0, // Offset for arena placement
>                     "AgentMoveSpeed": 10, // Agent movement speed
>                     "AgentRotationSpeed": 180, // Agent rotation speed
>                     "GameMode": 1, // Game mode (0 = single-targe, 1 = multi-target)
>                     "StartNumberOfTargets": 1, // Number of targets at start
>                     "TargetMinDistanceFromAgents": 10, // Minimum distance from agents for target spawn
>                     "TargetToTargetMinDistance": 10, // Minimum distance between targets
>                     "MaxTargets": 10, // Maximum number of targets allowed
>                     "RayHitObjectDetectionType": 1, // Raycast detection type
>                     "TargetGameObjects": "Wall,Obstacle,Object1" // Detectable game objects
>                 },
>                 "FitnessValues": { 
>                     "SectorExploration": -50, // Fitness for explored sectors
>                     "TargetsAcquired": -500 // Fitness for collected targets
>                 }
>             },
>             "UnityConfigurationMasterTournamentGraph": {}, // Unity config for master tournament graphs
>             "UnityConfigurationConvergenceGraph": {} // Unity config for convergence graphs
>         }
>     ],
>
>     "FinalMasterTournamentsConfiguration": {} // Configuration for final master tournaments
> }
> ```

### 2. Start WebAPI
Launch the GIANT WebAPI service 

### 3. Start EARS
> ``` cmd
> java -jar EARS.jar
> ```

### 4. Load the Configuration 
In EARS:
- Open the **Configuration** tab
- Load the previously created JSON configuration file
> <img width="1034" height="267" alt="load_config" src="https://github.com/user-attachments/assets/71e209e5-279b-48ee-98c1-32e93cedee18" />

### 5. Run the Optimization Process
Navigate to the **Overview** tab and start the evolutionary process.
> <img width="1274" height="108" alt="load_config" src="https://github.com/user-attachments/assets/8b99d94f-fad5-4c61-8c67-d10f20240898" />

### 6. Inspect Results
After completion, use the Stats tab to inspect:
- Fitness progression
- Best individuals
- Population statistics

> <img width="1765" height="899" alt="ears_gui_tab2 - Copy" src="https://github.com/user-attachments/assets/ea049659-23ab-4ebf-843f-1af5b1eee8bf" />


# Example: RoboStrike (Multi-Agent)
The [RoboStrike problem domain](https://github.com/UM-LPM/GIANT/wiki/Robostrike-Problem-Domain) is a competitive multi-agent domain in which two tank agents compete in a 1v1 scenario, collecting power-ups such as ammo, health, and shields while attempting to destroy their opponent. In this example, agents are evolved using a Coevolutionary Algorithm (CoEA) with rating-based evaluation (TrueSkill) and master tournaments enabled.

## Key Differences from the Single-Agent Setup
- `ExecuteMasterTournaments = true` (+ UnityConfigurationMasterTournamentGraph)
- `TeamsPerMatch = 2`
- `EvaluatorType = 2` (competitive + rating evaluation)
- `CompetitionOrganizationType = 6` (Similar Strength Opponent Sampling)
- `RatingSystemType = 0` (TrueSkill)
- `RequiredEvalsCalcMethod = "SSOS"`
- Hall of Fame enabled for competitive selection

## Optimization Workflow
### 1. Define the Configuration File
> ```json
> { 
> 	"CoordinatorURI": "http://localhost:4000/",
> 	"EvalEnvInstanceURIs": "http://localhost:4444/",
> 	"DestinationFilePath": "...\\Robostrike\\",
> 	"JsonBodyDestFilePath": "...\\jsonBody.json",
> 	"ImagePath": "...\\images\\",
> 	"UnityGameFile": "GIANT.exe",
> 	"UnityExeLocation": "...\\Builds\\",
> 	"UnityConfigDestFilePath": "...\\conf.json",
> 	"MultiConfigurationPrograssDataFilePath": "...\\multiConfigurationPrograssData.ser",
> 	"ExecuteMasterTournaments": true,
> 	"BuildConvergenceGraphs": false,
> 	"ExecuteFinalMasterTournaments": false,
> 	"InitialSeed": 123456,
> 	"SetInitialSeedForEachConfigurationRun": true,
> 	"Configurations": [
> 		{
> 			"Name": "TrueSkill_Default_SSOS",
> 			"NumberOfReruns": 1,
> 			"EARSConfiguration": {
> 				"AlgorithmType": 2,
> 				"ProblemType": 1,
> 				"ProblemName": "Robostrike",
> 				"FitnessEvaluations": 4000,
> 				"Generations": 0,
> 				"PopSize": 30,
> 				"CrossoverProb": 0.75,
> 				"MutationProb": 0.25,
> 				"NumOfTournaments": 4,
> 				"MinTreeDepth": 5,
> 				"MaxTreeStartDepth": 6,
> 				"MaxTreeEndDepth": 11,
> 				"MaxTreeSize": 100,
> 				"ElitismProb":  0.05,
> 				"SeqSelNumOfChildren": 3,
> 				"TargetGameObjectCount": 6,
> 				"InitPopGeneratorMethod": "Random",
> 				"Functions": "behaviour.tree.Sequencer,behaviour.tree.Selector,behaviour.tree.Inverter",
> 				"Terminals": "behaviour.tree.sensors.RayHitObject,behaviour.tree.movement.MoveForward,behaviour.tree.movement.Rotate,behaviour.tree.robostrike.Shoot,behaviour.tree.robostrike.HealthLevelBellow,behaviour.tree.robostrike.ShieldLevelBellow,behaviour.tree.robostrike.AmmoLevelBellow",
> 				"FeasibilityControlOperators": ["GPTreeExpansionOperator-{}","GPDepthBasedTreePruningOperator-{}"],
> 				"BloatControlOperators": [],
> 				"ProblemEvaluatorType": 1,
> 				"LastEvalIndividualFitnessesRatingCompositionType": 0,
> 				"HallOfFameSize": 200,
> 				"RequiredEvalsCalcMethod": "SSOS",
> 				"RequiredEvalsCalcMethodParams": {
> 					"EvalsPerMatch": 2
> 				}
> 					
> 			},
> 			"EncapsulatedNodeDefinitions": [],
> 			"UnityConfiguration": {
> 				"AutoStart": true,
> 				"ProblemDomain": "Robostrike",
> 				"CoordinatorURI": "http://localhost:4000/",
> 				"IndividualsSourceJSON": "...\\Robostrike\\",
> 				"IndividualsSourceSO": "Assets\\Resources\\SOs\\Robostrike",
> 				"ConvertSOToJSON": false,
> 				"StartCommunicatorURI": "http://localhost:4444/",
> 				"TimeScale": 20,
> 				"FixedTimeStep": 0.02,
> 				"RerunTimes": 1,
> 				"InitialSeed": 963852,
> 				"Render": false,
> 				"RandomSeedMode": 1,
> 				"SimulationSteps": 2000,
> 				"SimulationTime": 0,
> 				"DebugCategories": [],
> 				"IncludeEncapsulatedNodesToFreqCount": false,
> 				"EvaluatorType": 2, 
> 				"RatingSystemType": 0,
> 				"CreateNewTeamsEachRound": false,
> 				"CompetitionOrganizationType": 6,
> 				"CompetitionRounds": -1,
> 				"TeamsPerMatch": 2,
> 				"TeamSize": 1,
> 				"SwapCompetitionMatchTeams": false,
> 				"IncludedEnvironments": ["1v1"],
> 				"MaxSimultaneousEnvironments": 20,
> 				"IncludeNodeCallFrequencyCounts": true,
> 				"ProblemConfiguration": {
> 					"DecisionRequestInterval": 2,
> 					"ArenaSizeX": 20,
> 					"ArenaSizeY": 20,
> 					"ArenaSizeZ": 0,
> 					"ArenaOffset": 3.0,
> 					"AgentAimFitnessUpdateInterval": 4,
> 					"AgentMoveFitnessMinDistance": 4,
> 					"AgentMoveFitnessUpdateInterval": 5,
> 					"AgentNearWallUpdateInterval": 6,
> 					"AgentMoveSpeed": 8,
> 					"AgentRespawnType": 0,
> 					"AgentRotationSpeed": 150,
> 					"AgentStartAmmo": 0,
> 					"AgentStartHealth": 10,
> 					"AgentStartShield": 0,
> 					"AgentTurrentRotationSpeed": 180,
> 					"AmmoBoxSpawnAmount": 2,
> 					"AmmoPowerUpValue": 10,
> 					"DestroyMissileAfter": 1,
> 					"GameMode": 0,
> 					"GameScenarioType": 1,
> 					"HealthBoxSpawnAmount": 1,
> 					"HealthPowerUpValue": 5,
> 					"MaxAmmo": 20,
> 					"MaxHealth": 10,
> 					"MaxShield": 10,
> 					"MinPowerUpDistance": 8,
> 					"MinPowerUpDistanceFromAgents": 8.0,
> 					"MissileDamage": 2,
> 					"MissileShootCooldown": 1,
> 					"MissleLaunchSpeed": 20,
> 					"ShieldBoxSpawnAmount": 1,
> 					"ShieldPowerUpValue": 5,
> 					"RayHitObjectDetectionType": 1,
> 					"TargetGameObjects": "Agent,Wall,Object1,Object2,Object3,Object4"
> 				},
> 				"FitnessValues": 
> 				{ 
> 					"SectorExploration": -5,
> 					"PowerUp_Pickup_Health": -10,
> 					"PowerUp_Pickup_Ammo": -15,
> 					"PowerUp_Pickup_Shield": -5,
> 					"MissilesFired": -50,
> 					"MissilesFiredAccuracy": -200,
> 					"SurvivalBonus": -5,
> 					"OpponentTrackingBonus": -5,
> 					"OpponentDestroyedBonus": -500,
> 					"DamageTakenPenalty": 50
> 				}
> 			},
> 			"UnityConfigurationMasterTournamentGraph": {
> 				"AutoStart": true,
> 				"ProblemDomain": "Robostrike",
> 				"CoordinatorURI": "http://localhost:4000/",
> 				"IndividualsSourceJSON": "...\\Robostrike\\",
> 				"IndividualsSourceSO": "Assets\\Resources\\SOs\\Robostrike",
> 				"ConvertSOToJSON": false,
> 				"StartCommunicatorURI": "http://localhost:4444/",
> 				"TimeScale": 20,
> 				"FixedTimeStep": 0.02,
> 				"RerunTimes": 1,
> 				"InitialSeed": 963852,
> 				"Render": false,
> 				"RandomSeedMode": 1,
> 				"SimulationSteps": 2000,
> 				"SimulationTime": 0,
> 				"DebugCategories": [],
> 				"IncludeEncapsulatedNodesToFreqCount": false,
> 				"EvaluatorType": 2, 
> 				"RatingSystemType": 0,
> 				"CreateNewTeamsEachRound": false,
> 				"CompetitionOrganizationType": 0,
> 				"CompetitionRounds": -1,
> 				"TeamsPerMatch": 2,
> 				"TeamSize": 1,
> 				"SwapCompetitionMatchTeams": false,
> 				"IncludedEnvironments": ["1v1"],
> 				"MaxSimultaneousEnvironments": 20,
> 				"IncludeNodeCallFrequencyCounts": true,
> 				"ProblemConfiguration": {
> 					"DecisionRequestInterval": 2,
> 					"ArenaSizeX": 20,
> 					"ArenaSizeY": 20,
> 					"ArenaSizeZ": 0,
> 					"ArenaOffset": 3.0,
> 					"AgentAimFitnessUpdateInterval": 4,
> 					"AgentMoveFitnessMinDistance": 4,
> 					"AgentMoveFitnessUpdateInterval": 5,
> 					"AgentNearWallUpdateInterval": 6,
> 					"AgentMoveSpeed": 8,
> 					"AgentRespawnType": 0,
> 					"AgentRotationSpeed": 150,
> 					"AgentStartAmmo": 0,
> 					"AgentStartHealth": 10,
> 					"AgentStartShield": 0,
> 					"AgentTurrentRotationSpeed": 180,
> 					"AmmoBoxSpawnAmount": 2,
> 					"AmmoPowerUpValue": 10,
> 					"DestroyMissileAfter": 1,
> 					"GameMode": 0,
> 					"GameScenarioType": 1,
> 					"HealthBoxSpawnAmount": 1,
> 					"HealthPowerUpValue": 5,
> 					"MaxAmmo": 20,
> 					"MaxHealth": 10,
> 					"MaxShield": 10,
> 					"MinPowerUpDistance": 8,
> 					"MinPowerUpDistanceFromAgents": 8.0,
> 					"MissileDamage": 2,
> 					"MissileShootCooldown": 1,
> 					"MissleLaunchSpeed": 20,
> 					"ShieldBoxSpawnAmount": 1,
> 					"ShieldPowerUpValue": 5,
> 					"RayHitObjectDetectionType": 1,
> 					"TargetGameObjects": "Agent,Wall,Object1,Object2,Object3,Object4"
> 				},
> 				"FitnessValues": 
> 				{ 
> 					"SectorExploration": -5,
> 					"PowerUp_Pickup_Health": -10,
> 					"PowerUp_Pickup_Ammo": -15,
> 					"PowerUp_Pickup_Shield": -5,
> 					"MissilesFired": -50,
> 					"MissilesFiredAccuracy": -200,
> 					"SurvivalBonus": -5,
> 					"OpponentTrackingBonus": -5,
> 					"OpponentDestroyedBonus": -500,
> 					"DamageTakenPenalty": 50
> 				}
> 			},
> 			"UnityConfigurationConvergenceGraph": {}
> 		}
> 		],
> 	"FinalMasterTournamentsConfiguration": {}
> }
> ```

### 2. Start the WebAPI
Launch the WebAPI service

### 3. Start EARS
```cmd
java -jar EARS.jar
```

### 4. Load the Configuration 
In EARS:
- Open the **Configuration** tab
- Load the previously created JSON configuration file
> <img width="1034" height="267" alt="load_config" src="https://github.com/user-attachments/assets/71e209e5-279b-48ee-98c1-32e93cedee18" />

### 5. Run the Optimization Process
Navigate to the **Overview** tab and start the evolutionary process.
> <img width="1274" height="108" alt="load_config" src="https://github.com/user-attachments/assets/8b99d94f-fad5-4c61-8c67-d10f20240898" />

### 6. Inspect Evolutionary Statistics
Use the Stats tab to examine:
- Fitness progression
- Best individuals
- Population statistics
> <img width="1264" height="737" alt="ears_gui_tab2_robstrike" src="https://github.com/user-attachments/assets/a11d18cb-a7a3-4e82-9639-461065cb4484" />


### 7. Analyze Master Tournament Results
To visualize master tournament outcomes, use the [EARS](https://github.com/UM-LPM/EARS/blob/gp/src/org/um/feri/ears/examples/GPAlgorithmProgressVisualization.ipynb), which utilizes Kotlin Notebook to visualize data.
> <img width="945" height="492" alt="masterTournament" src="https://github.com/user-attachments/assets/88ef97d4-1491-429a-bdce-0dd71f5b36d1" />

# Next Steps
The same workflow can be extended to other problem domains by adapting:
- `ProblemName`
- `EarsConfiguration`
- `UnityConfiguration`
- Post-optimization tournament executions
