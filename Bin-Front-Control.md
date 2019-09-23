# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Private Method](#private-method)

## Description

This class contains methods for handling all types of controls in treating books that enter the front bin.

## Properties

| Parameter | Description |
| --- | --- |
| _TargetBookRight | Target book for right bin. |
| _TargetBookLeft | Target book for left bin. |
| spawnControl | Reference for script BookSpawn. |
| instructorr | Reference for script Instruction. |
| dataCtrl | Reference for script GamePlayController. |

## Private Method

| Name| Description |
| --- | --- |
| OnTriggerEnter | Check if the collided book is either being the target on right bin and left bin, or not. Increase the dataCtrl.totalCorrectBook if the book is not a target from both bins, either way increase the dataCtrl.totalIncorrectBook. **col** The Collider that is being check.|