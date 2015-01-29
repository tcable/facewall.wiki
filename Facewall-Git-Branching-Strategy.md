# Facewall Git Branching Strategy

## What will there be?

* Master - There most of the code changes for the next release.
* Live - This will host the production quality code for user consumption.
* Feature Spikes - This will be a branch from master for any major tech spikes needed without breaking the master branch.

## How to use this:

* Any changes to the code:

local => master

* If you need to publish a release to live:

master => live

* If you need to generate a feature branch to test new features:

master => featureBranch

[Make changes in featureBranch]

featureBranch => master

![Branching_Strategy](https://drive.google.com/file/d/0B_-upRinTe45TVZFWl9qRUFyVkE/view?usp=sharing)
