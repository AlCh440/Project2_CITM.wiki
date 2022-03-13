# TDD

## Introduction

This document will show every team member what are our goals at a technological level, so we can work better and organize ourselves easier. 

### Technical Goals:
As a team in a second year of the degree, we might have some problems working or implementing some of these problems, so we might put a little more on these concepts:

- Tiled turn-based combat
- Enemy AI in tiled-based combat
- Level and weapon progresion
- History progression

## Target Hardware:
We assigned some requirements we think will be necessary, but this is just a guess and probably will change through the project

| **Hardware**        | **Requirements**                       |
| ------------------- | -------------------------------------- |
| **CPU**             | Intel Core i7-2720QM @ 2.2GHz (8 CPUs) |
| **GPU**             | nVidia 4200M                           |
| **RAM**             | 8192 MB                                |
| **Free disk space** | 200 MB                                 |
| **OS**              | Windows 10 Enterprise                  |


## External Software
The external software used for the development of this project will be the next one:
* Visual Studio 2019 / 2022
* Tiled
* Adobe Photoshop

## External Libraries
The external libraries we will use the following:
* SDL
* pugixml
* Brofiler

## Branches Policy: 

We will work with a basci gideline called gitflow, it will help us work with iterations in a circle flow. It will also help us create a hotfix branch to fix any problem in thew main branch. 

### Branch types

#### Master

The main branch were we will have the product, we will call them from 0.1 to 1.0, where we will have the minimum viable product.

#### Hotfix

A branch directly from the master. It will be used to work on bugs that are updated in master and are found out.

#### Release 

The release branch is a final step in the revision before updating the master branch. This branch should not be a place to work, just to revise the code and work done, to update the master.

#### Develop

The main branch to work on development, the only case where the development process is not done in the develop branch is because of the feature branch.

#### Feature 

A safe place to take a new feature into live, after having a the bases of the feature this branch should turn into develop as fast as it can.

<img src= "https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/TDD/gitflow.png" width="618" height="406">


## Naming Conventions

To maintain some sense in naming convention, the names should be descriptive and avoid abbreviation. These are some examples:

```
int attack;    // Good name, no abbreviation
int max_life;  // Acceptable, max is well known abbreviation.
int a // Cant understand what is it supposed to be.
int spd // Not known abbreviation.
```

### Variables
Variable names should be written all camelCase and using underscore between words.
```
int maxLife // Good
int max_life // Good convention, not for this project
```
### Constants
Constant variables should be named with uppercase and underscore between words:
```
const int MAX_ENTITIES = 5;    // Good
```
### Function Naming
Funcitons will be named with PascalCase:
```
CreateEntity()
GetPosition()
```

### Enumerators
Enumerator will alse be used as PascalCase:
```
enum PlayerType {
  SOLDIER = 0;
  TANK = 1;
};
```
## Performance budgets

The goal is to make the game run consistenly at 60 frames per second. To help ourselves make this posible we will use brofiler, an app that will help us see what processes take the most performance percentatge so we can focus on optimizing.

## Game Mechanics

Overview of mechanics in game

Game Structures (which contains the main classes: entities, level,UI, IA...)  - Imprescindible

Structure UML (to help Game Structures)  - Imprescindible

Main Loop

Game States

State Functionality


## Build Creation 

Here we have the builds from 0.1 to 1.0, we created them thinking what is best for the team, so we may adapt them to reach the deliveries of project II.

### 0.1
> FPS limitation<br/>
> God mode<br/>
> Basic entity<br/>
> Basic player
### 0.2
> Basic enemy<br/>
> Player movement (in and out of combat)<br/>
> Basic map implementation
### 0.3
> Enemy movement<br/>
> Player and enemy attack<br/>
> Win/Lose conditions in fight<br/>
> Out of fight transition<br/>
### 0.4
> Menu implementation<br/>
> Town map implementation<br/>
> Map transition
### 0.5
> Basic main menu<br/>
> Font and text integration<br/>
> XML saving system
### 0.6
> AI implementation and improvement<br/>
> Narrative checkpoints<br/>
> Music implementation <br/>
> Shop implentation
### 0.7
> Sound (fx) implementation<br/>
> Finishing main menu<br/>
### 0.8
> Final Boss<br/>
> Revising previous points
### 0.9
> Polish
### 1.0
> Bug fixing
# External Software
## Files format

This is a list of the format of the files we will be using
### Art 

- .png

### Audio

- .ogg
- .wav

### Data saving

- .xml
<p>&nbsp;</p>


