# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Public Method](#public-method)

## Description

This class contains methods to handle all types of controls in randomizing the books that come out.

## Properties

| Parameter | Description |
| --- | --- |
| gamePlayControl | Reference for total number of correct books. |
| bookTemplate | Book template which will be spawned. |
| shapesOfBook | List of shape sprites to implement when a book is spawned. |
| colorsOfBook | List of color name to implement when a book is spawned. |
| books | List for spawned book. |
| loadFirstInstruction  | Define if first instruction finished playing. |
| maxBookRespawn| Define maximum book allowed every spawn. |

## Public Method

| Name| Description |
| --- | --- |
| Start | Start method sets up 4 initial books. |
| Update | The method will spawn books after the first instruction is finished playing and when the game has 0 to less than 4 books. If the total number of correct books on both bins are equal or greater than 5, disable the grab of all books. |
| RandomizeContentBook | Method to spawn a book with randomized color and shape based on bookTemplate. Spawned books are randomly positioned based on the parent and added to the spawned books list. |