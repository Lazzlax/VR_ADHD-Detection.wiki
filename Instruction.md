# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Public Method](#public-method)

## Description

This class contains methods for handling all types of controls in playing game instructions.

## Properties

| Parameter | Description |
| --- | --- |
| bookSpawner | Reference for list of shapes and colors from BookSpawn. |
| gameControl | Reference for totalInstructionRepeat from GamePlayController. |
| menuInstruction | Reference for Instruction Menu. |
| playerViewObj | Reference for object in player's camera. |
| targetBookRight | Target book from Right bin. |
| targetBookLeft | Target book from Left bin. |
| _colorsOfBook | List of book color names. |
| _shapesOfBook | List of book shape sprites. |
| audioSource | A representation of audio sources in 3D. |
| InstructionVoices | List of AudioClips for instruction voice. |
| VoicesOfColor | List of AudioClips for color voice. |
| VoicesOfShape | List of AudioClips for shape voice. |
| VoicesOfTargetLocation | List of AudioClips for target location voice. |
| voiceOfEnd | AudioClips for game end voice. |
| completeAudio | Condition to check if the audio is complete. |

## Public Method

| Name| Description |
| --- | --- |
| Start | Fill the target location and book attributes in target bins. Playing the full intruction audio. |
| GenerateTarget | Generate randomized book and target location. **colors** List of colors that is used to determined the randomized target book. **shapes ** List of shapes that is used to determined the randomized target book. **targetLocation** The String that is filled with target location. |
| Validate | Method to validate atribute similarity at different locations. |
| PrepareInstructionVoices | Fill the audio based on the target book into the instruction sequences. |
| PlayInstructionSequence | This method will be called to play audio instruction sequences. |
| PlayAudiosSequentially | This method will play audio in sequence automatically because the audio is divided. And will activate the instruction menu in hierarchy after the audio sequences is complete. |
| GetClipFromColor | Method to get associated audio from the target book's color. **targetBook** The variable to check color from target book. |
| GetClipFromShape | Method to get associated audio from the target book's shape. **targetBook** The variable to check shape from target book. |
| GetClipFromLocation | Method to get associated audio from the target book's location. **targetBook** The variable to check location from target book. |
| RepeatInstruction | MeMethod to repeat the instruction and inactivate the menu instruction. |
| PlaySortingGame | Method to start playing the game and inactivate the instruction menu. |
| PlayEnd | Method to play game end audio instruction of game over and activate the game over menu. |