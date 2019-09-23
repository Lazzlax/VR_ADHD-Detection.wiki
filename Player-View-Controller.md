# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Public Method](#public-method)
- [Private Method](#private-method)

## Description

This class contains methods to handle all types of controls in player view checking.

## Properties

| Parameter | Description |
| --- | --- |
| gameControl | Reference for total time look at desk and not look at desk. |
| lookDesk | Marker condition of player view direction. |

## Public Method

| Name| Description |
| --- | --- |
| Start | First, set up the variable lookDesk into true to assume that player looking at desk. |
| Update | Increase the total time look at desk and not look at desk based on player's view direction. |

## Private Method

| Name| Description |
| --- | --- |
| OnTriggerStay | If this object's collider stay collide with certain colliders, it can be assumed that the player is looking at Desk. **other** The Collider that is being check. |
| OnTriggerExit | If this object's collider exit collision with certain colliders, it can be assumed that the player is not looking at Desk. **other** The Collider that is being check. |