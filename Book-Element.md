# Table of Contents

- [Description](#description)
- [Properties](#properties)
- [Private Method](#private-method)

## Description

This class contains methods to handle all types of controls in treating books against collide objects.

## Properties

| Parameter | Description |
| --- | --- |
| color | Color of book. |
| shape | Shape of book. |
| inRecord | Identify this book is recorded to database or not. |
| inArea | Identify this book is in area of desk or not. |

## Private Method

| Name| Description |
| --- | --- |
| OnCollisionEnter | Check if the collided book is either being the floor or ObjectOutOfArea. The book will be removed from the list of books and will be destroyed from hierarchy after five second. **col** This parameter is an object collided with the Bin.|