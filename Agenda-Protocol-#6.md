Group: Tevej

Date: 20/9-2018

Chair: Vidar Magnusson

Participants: Theodor Angergård, Eric Carlsson, Vidar Magnusson, Erik Jergeus, Jacob Pedersen

## Reports from previous meeting

Travis has correct notification settings

Written more user stories and fixed a bit on the existing

The user stories in RAD should be written with correct formalia

UML is kinda fixed, should be updated though

SDD has been worked on

STAN has been installed on Vidde's computer

## Objectivies

Deicide what to be done until next assistant meeting.

Make a (temporary) rendering system
* Portals has an idea: We have a non-system that listens on new entities in model-engine, when new entity "will this need to be rendered?, add texture via map", Every update cycle, render the entities that need to be rendered

Code more

Fix check style? (should be some premade xml files)



## Discussion items

Before approve merge branch, check find bugs rapport

Change meeting time

Next time we program

What we have left on model base

How does view and model work together?
* When creating entity in entity factory, create model entity and sprite component, then send this to separate systems. This puts factories in view, which does not put model independent... not good
* Can make 2 separate factories for view and model. 
* Entity-manager has our engine and can be our face outwards towards view

## Outcomes



When start user stories, think in small tasks/issues

## Assignments

: Move Ashley package into model

**Vidde:** Add ignore to find bugs on factory stuff



**Vidde** changes Travis notifications to only post error on failed builds

**Vidde & LP:** Write more user stories

**Vidde & LP:** Move user stories to RAD

**Jerge & Portals:** Create UML-diagram

**Everyone that is available:** Write the SDD document

**Vidde:** Wanted to look at STAN a bit

### Stuff to ask our mentor next meeting:

Can we focus people on certain stuff, such as X people does view, X people does model etc.

## Do at end of meeting: Update github with good stuff