# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Public Method](#public-method)

## Description

This class contains methods for handling all types of controls in collecting data and managing the game's course

## Properties

| Parameter | Description |
| --- | --- |
| dataControl | Reference for using method from DataControl. |
| voiceInstruction | Reference for playing the last audio of game ending. |
| UIEndGame | UI Menu shown when game is over. |
| playerView | Player view GameObject on camera which will be turned off. |
| maxCorrectRight | Maximum correct book right bin. |
| maxCorrectLeft | Maximum correct book left bin. |
| totalTime | Total time when user is playing this stage. |
| totalTimeHoldBook | Total time when user is holding each book. |
| totalTimeLookDesk | Total time when user is looking at desk. |
| totalTimeLookNonDesk | Total time when user is looking not at desk. |
| totalCorrectlyRight | Total correct books in the right bin on this stage. |
| totalCorrectlyLeft | Total correct books in the left bin on this stage. |
| totalCorrectlyFront | Total correct books in the front bin on this stage. |
| totalIncorrectBook | Total incorrect books in each bin on this stage. |
| totalInstructionRepeat | Total instruction repeats on this stage. |
| completeAct | Action marker when the game is over. |
| delayTime | Delay for UI pop out when the game is over. |

## Public Method

| Name| Description |
| --- | --- |
| Update | Total time when playing this game will be increased until the condition is fulfilled. If the correct book on right and left bin are equal or more than 5, the game is over after 5 seconds. |
| DisableGrabbableObject| This method is used to disable grabbing function in every book. |