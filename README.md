# GAME PROGRAMMING - EX - 6

## EXP - 6 AI Random Roam with Chase - Unreal Engine

### Name : Ashqar Ahamed S T
### Reg no : 212224240018

##  Aim
To create an AI character in Unreal Engine that roams randomly within a NavMesh area and chases the player when they come within a certain range, using Behavior Trees, Blackboard, and AI Perception.

##  Procedure

1. **Setup Navigation**
   - Add a `NavMeshBoundsVolume` to your level and scale it to cover the roamable area.
   - Press **P** to confirm the green nav area is visible (indicating navigable space).

2. **Create AI Character**
   - Create a Blueprint character (e.g., `BP_AIEnemy`) with a skeletal mesh and AIController class.
   - Create an AI Controller Blueprint (e.g., `BP_AIController`) and assign it to the character.

3. **Enable AI Perception**
   - In `BP_AIController`, add an `AIPerception` component.
   - Configure a **Sight** sense (set detection range, lose sight range, peripheral vision angle).
   - Bind `OnPerceptionUpdated` to update a blackboard value (e.g., `CanSeePlayer` and `PlayerActor`).

4. **Set Up Blackboard**
   - Create a Blackboard with the following keys:
     - `TargetLocation` (Vector)
     - `PlayerActor` (Object)
     - `CanSeePlayer` (Bool)

5. **Create Behavior Tree (BT_AI)**
   - Structure it like this:

     ```
     Root
     └── Selector
         ├── Sequence (Chase Player)
         │   ├── Blackboard Check: CanSeePlayer == true
         │   └── Move To: PlayerActor
         └── Sequence (Random Roam)
             ├── Task: Find Random Location → TargetLocation
             └── Move To: TargetLocation
     ```

6. **Custom Task: Find Random Location**
   - Create a new `BTTask_BlueprintBase` to get a random reachable point using:
     ```cpp
     UNavigationSystemV1::GetRandomReachablePointInRadius()
     ```
   - Set the result to the `TargetLocation` blackboard key.

7. **Test the AI**
   - Add a player character to the level.
   - Place the AI enemy in the map and assign its controller and behavior tree.
   - Press **Play**: the AI should roam when the player is far and chase the player when within sight.
  

## Output

### AI Character:

<img width="1916" height="1138" alt="AI_Charac" src="https://github.com/user-attachments/assets/5be7e3c8-fc06-45c1-a132-239bc3e383ad" />

### AI Controller:

<img width="1917" height="1140" alt="AI_Cont" src="https://github.com/user-attachments/assets/24a80c98-79f5-4c00-bf45-2b71b7fd5849" />

### BlackBoard:

<img width="1917" height="1140" alt="BB" src="https://github.com/user-attachments/assets/285bc644-b720-4b94-9264-f08dd792e507" />

### Behaviour Tree:

<img width="1912" height="1138" alt="BT" src="https://github.com/user-attachments/assets/c4a3cad7-e6f1-4cd2-8499-4fef479b23f2" />

### Behaviour Tree Services:

<img width="1916" height="1140" alt="BT_Service" src="https://github.com/user-attachments/assets/b132234e-22eb-4908-ac63-3496dda8d810" />

### Final Output:

<img width="1917" height="1140" alt="AI_character_level" src="https://github.com/user-attachments/assets/86fd23f7-4050-47e1-906f-a87b07fb763e" />



## Result
The AI character roams randomly within a defined area. When the player enters its sight range, the AI stops roaming and begins to chase the player until the player is out of sight, after which it resumes roaming.
