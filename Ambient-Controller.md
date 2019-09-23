# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Public Method](#public-method)

## Description

This class contains methods to handle all types of ambient sound controls while the game is playing.

## Properties

| Parameter | Description |
| --- | --- |
| audioSource | A representation of audio sources in 3D. |
| clips | List of AudioClips for contain the audio. |
| timeBetween | Current delay between each audio. |
| minTimeBetween | Minimal delay between each audio. |
| maxTimeBetween | Maximum delay between each audio. |

## Public Method

| Name| Description |
| --- | --- |
| Update | Reduced the value of timeBetween |
| LateUpdate | Playing the audio when the audioSource is not playing and the current delay is equal or less than 0. |