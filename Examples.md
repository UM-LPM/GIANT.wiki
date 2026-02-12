This page provides a demonstration of the GiANT platform for optimizing agents in both single-agent and multi-agent scenarios. For the single-agent scenario, the [Collector simulation environment](https://github.com/UM-LPM/GIANT/wiki/Collector-Problem-Domain) is employed, where agents are tasked with gathering items distributed across the grid while minimizing travel time and avoiding obstacles. For the multi-agent scenario, the GIANT platform is used to evolve a population of individuals using the Coevolutionary Algorithm (CoEA) in the [RoboStrike simulation environment](https://github.com/UM-LPM/GIANT/wiki/Robostrike-Problem-Domain). RoboStrike is a competitive multi-agent environment in which two agents, represented as tanks, compete against each other. Agent must collect power-ups, such as ammo, health, and shields, to defeat their opponent.

Follow the [platform setup guide](https://github.com/UM-LPM/GIANT/wiki/Platform-Setup-(Developer)) to set up the GIANT platform as a developer or head to the [releases](https://github.com/UM-LPM/GIANT/releases) and download the latest release.

# 1. Example: Collector (Single-Agent)

Optimization process:
1. Define the configuration file (set up the appropriate paths and configure params by your experiment requirements)
> ```json
> { 
> 	"CoordinatorURI": "http://localhost:4000/",
> 	"EvalEnvInstanceURIs": "http://localhost:4444/, http://localhost:4445/, http://localhost:4446/",
> 	"DestinationFilePath": "...\\Collector\\",
> 	"JsonBodyDestFilePath": "...\\jsonBody.json",
> 	"ImagePath": "...\\images\\",
> 	"UnityGameFile": "GIANT.exe",
> 	"UnityExeLocation": "...\\Builds\\",
> 	"UnityConfigDestFilePath": "...\\conf.json",
> 	"MultiConfigurationPrograssDataFilePath": "...\\multiConfigurationPrograssData.ser",
> 	"ExecuteMasterTournaments": false,
> 	"BuildConvergenceGraphs": false,
> 	"ExecuteFinalMasterTournaments": false,
> 	"InitialSeed": 123456,
> 	"SetInitialSeedForEachConfigurationRun": true,
> 	"Configurations": [
> 		{
> 			"Name": "Collector",
> 			"NumberOfReruns": 1,
> 			"EARSConfiguration": {
> 				"AlgorithmType": 2,
> 				"ProblemType": 1,
> 				"ProblemName": "Collector",
> 				"FitnessEvaluations": 2100,
> 				"Generations": 0,
> 				"PopSize": 100,
> 				"CrossoverProb": 0.75,
> 				"MutationProb": 0.25,
> 				"NumOfTournaments": 2,
> 				"MinTreeDepth": 5,
> 				"MaxTreeStartDepth": 6,
> 				"MaxTreeEndDepth": 10,
> 				"MaxTreeSize": 50,
> 				"ElitismProb":  0.05,
> 				"SeqSelNumOfChildren": 3,
> 				"TargetGameObjectCount": 3,
> 				"InitPopGeneratorMethod": "Random",
> 				"Functions": "behaviour.tree.Sequencer,behaviour.tree.Selector,behaviour.tree.Inverter",
> 				"Terminals": "behaviour.tree.sensors.RayHitObject,behaviour.tree.movement.MoveForward,behaviour.tree.movement.Rotate",
> 				"FeasibilityControlOperators": ["GPTreeExpansionOperator-{}","GPDepthBasedTreePruningOperator-{}"],
> 				"BloatControlOperators": [],
> 				"ProblemEvaluatorType": 1,
> 				"LastEvalIndividualFitnessesRatingCompositionType": 0,
> 				"HallOfFameSize": 0,
> 				"RequiredEvalsCalcMethod": "POP_SIZE",
> 				"RequiredEvalsCalcMethodParams": {
> 					"EvalsPerMatch": 1
> 				}
> 			},
> 			"EncapsulatedNodeDefinitions": [],
> 			"UnityConfiguration": {
> 				"AutoStart": true,
> 				"ProblemDomain": "Collector",
> 				"CoordinatorURI": "http://localhost:4000/",
> 				"IndividualsSourceJSON": "...\\Collector\\",
> 				"IndividualsSourceSO": "Assets\\Resources\\SOs\\Collector",
> 				"ConvertSOToJSON": false,
> 				"StartCommunicatorURI": "http://localhost:4444/",
> 				"TimeScale": 15,
> 				"FixedTimeStep": 0.02,
> 				"RerunTimes": 1,
> 				"InitialSeed": 963852,
> 				"Render": false,
> 				"RandomSeedMode": 1,
> 				"SimulationSteps": 3000,
> 				"SimulationTime": 0,
> 				"DebugCategories": [],					  
> 				"IncludeEncapsulatedNodesToFreqCount": false,
> 				"EvaluatorType": 0, 
> 				"RatingSystemType": -1,
> 				"CreateNewTeamsEachRound": false,
> 				"CompetitionOrganizationType": 3,
> 				"CompetitionRounds": -1,
> 				"TeamsPerMatch": 1,
> 				"TeamSize": 1,
> 				"SwapCompetitionMatchTeams": false,
> 				"IncludedEnvironments": ["Base"],
> 				"MaxSimultaneousEnvironments": 30,
> 				"IncludeNodeCallFrequencyCounts": false,
> 				"ProblemConfiguration": {
> 					"DecisionRequestInterval": 2,
> 					"ArenaRadius": 18,
> 					"ArenaOffset": 0.0,
> 					"AgentMoveSpeed": 10,
> 					"AgentRotationSpeed": 180,
> 					"GameMode": 1,
> 					"StartNumberOfTargets": 1,
> 					"TargetMinDistanceFromAgents": 10,
> 					"TargetToTargetMinDistance": 10,
> 					"MaxTargets": 10,
> 					"RayHitObjectDetectionType": 1,
> 					"TargetGameObjects": "Wall,Obstacle,Object1"
> 				},
> 				"FitnessValues": 
> 				{ 
> 					"SectorExploration": -50,
> 					"TargetsAcquired": -500
> 				}
> 			},
> 			"UnityConfigurationMasterTournamentGraph": {},
> 			"UnityConfigurationConvergenceGraph": {}
> 		}
> 	],
> 	"FinalMasterTournamentsConfiguration": {}
> }
> ```
2. Start WebAPI
3. Start EARS using the following command:
> ``` cmd
> java -jar EARS.jar
> ```
4. In EARS, load the configuration file from the "Configuration" tab
> <img width="1034" height="267" alt="load_config" src="https://github.com/user-attachments/assets/71e209e5-279b-48ee-98c1-32e93cedee18" />

5. Run the optimization process from the "Overview" tab
> <img width="1274" height="108" alt="load_config" src="https://github.com/user-attachments/assets/8b99d94f-fad5-4c61-8c67-d10f20240898" />
6. Analyze the results in the "Stats" tab
> <img width="1765" height="899" alt="ears_gui_tab2" src="https://github.com/user-attachments/assets/72406b78-c7d3-4a17-8e67-183ee2157fae" />


# 2. Example: RoboStrike (Multi-Agent)