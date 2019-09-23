# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Private Method](#private-method)

## Description

This class contains methods to handle all types of controls in treating books that go into the right and left bins

## Properties

| Parameters | Description |
| --- | --- |
| TargetBook | Target book for this Bin. |
| locationBin | Bin location. |
| instructor | Reference for target book from right and left bin. |
| spawnControl | Reference for access list of books. |
| dataControl | Reference for access data correct and incorrect books. |

## Private Methods

| Name| Description |
| --- | --- |
| OnTriggerEnter | Check if the collided book is either being the target on right bin and left bin. Increase the dataCtrl.totalCorrectlyRight if the book is a target from right bin, Increase the dataCtrl.totalCorrectlyLeft if the book is a target from left bin, either way increase the dataCtrl.totalIncorrectBook. **col** This parameter is an object collided with the Bin. |