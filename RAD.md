# Requirements Analysis Document 
# for tevej oopp project

### Authors
Theodor Angergård, Eric Carlsson, Erik Jergéus, Vidar Magnusson, Jacob Pedersen

### Date
12/9 - 2018

### Version 1.0 

---

## Table of contents

- [Introduction](#1-introduction)
   - [Definitions, acronyms and abbreviations](#11-definitions-acronyms-and-abbreviations)
- [Requirements](#2-requirements)
   - [User Stories](#21-user-stories)
- [Domain Model](#3-domain-model)
   - [Class Responsibilities](#31-class-responsibilities)

---

## 1 Introduction 

The project is a simulation/strategy game where the user can build buildings, gather resources and then use the resources to progress in the game. 

### 1.1 Definitions, acronyms and abbreviations

---

## 2 Requirements

### 2.1 User Stories

As a user, I want to be able to start the application:
  Acceptance Criteria:
- [ ] Start the application.

As a user, I want to be able to see the world:
  Acceptance Criteria:
- [ ] Create the world.
- [ ] Decide on world geography.
- [ ] Create the world tiles.
- [ ] Create Camera.
- [ ] Create a rendering system.
- [ ] See the world tiles.
- - [ ] Display sprites on tiles.

As a user, I want to be able to navigate the world
Acceptance Criteria:
- [ ] Use the keyboard to move the camera. 
- - [ ] Create input system (with a hotkey)
- - [ ] Update Camera with new position

As a user, I want to see the resources in the world
Acceptance Criteria:
- [ ] Create resources
- [ ] Place resources in the world
- [ ] Display resources on the tiles
- - [ ] Add resources to the rendering system
- - [ ] Create sprites (or use some free assets from ze internets) for resources

As a user I want buildings to exist.
Acceptance Criteria:
- [ ] Create buildings
- [ ] Add buildings to rendering system
- - [ ] Add sprites for buildings

As a user, I want to be able to see a basic GUI.
Acceptance Criteria:
- [ ] Add support for basic GUI.

As a user, I want to be able to use the mouse pointer for GUI interaction.
Acceptance Criteria:
- [ ] Create pointer (might be automatically created)
- [ ] Add listener for pointer into the input system
- - [ ] Convert the clicked pixel measurement from the listener, to which tile was clicked

As a user, I want to build buildings
Acceptance Criteria:
- [ ] Choose a building to be placed.
- - [ ] Make a temporary hotkey for building a specific building- [ ] Click on a tile to place the building.

As a user, I want to have an inventory.
Acceptance Criteria:
- [ ] Add inventory.
- [ ] Display the inventory in the GUI.
- [ ] Add possibility for buildings/resources to add/remove resources from the inventory.

As a user, I want to be able to gather resources.
Acceptance Criteria:
- [ ] Build Resource generating building
- - [ ] Put resource into inventory

As a user, I want to know if I can place buildings
Acceptance Criteria:
- [ ] Show building next to mouse pointer.
- [ ] Display error if the placement is invalid.
- [ ] Make the buildings cost resources to be placed

As a user, I want to know what resources I have
Acceptance Criteria:
- [ ] Create a GUI that reflects the current amount of resources

As a user, I want to know what buildings I can build
Acceptance Criteria:
- [ ] Display the available buildings in the GUI.
- [ ] Disable the unavailable building due to lack of resources. 

As a user, I want to be able to also navigate the world with the mouse.
Acceptance Criteria:
- [ ] Move the camera when the (middle?) mouse button is pressed and held, in the style of moving paper sheet. 

As a user I want buildings to cost resources.
Acceptance Criteria:
- [ ] Require resources to build a building.
- [ ] Remove the spent resources from the player inventory.
- [ ] Show this information in some elegant way when trying to build a building.

As a user, I want to be able to upgrade buildings.
Acceptance Criteria:
- [ ] Gui for upgrading buildings (button when the build is pressed?)
- [ ] Some visual change (perhaps).
- [ ] Some improvement in the building's functionality.

As a user, I want finite resources to be able to deplete.
Acceptance Criteria:
- [ ] Add or make some resources finite.
- [ ] When the resource depletes, remove the ability to extract more from it.
- [ ] Remove the resource from the world when depleted.

As a user, I want there to be a home building.

Acceptance Criteria:
- [ ] Add building home.
- [ ] Add functionality for Home to house population.

As a user, I want to start with a home.
Acceptance Criteria:
- [ ] Decide on starting location for the home.
- [ ] Add the home to the end of new world generation.
### 2.2 User Interface

![Initial User Interface Sketch](https://lh3.googleusercontent.com/6x6qPHh29CY4fU1a4qvuzWVFejRle9cPjJLVwIIpeD-wyL78-fyD_T3io8W5ETfGh-gFpWe9Ub8QFepiZ578bq-F9HoWLyRVuqSQ31TZ9goanNwiEaeg7Wx2xeuOaDRp59gHUj3NRWR-uxKdK7iLGk6T59yM7TP0vf5qYPn9K3tL5e9bnQzG70-swFPCB5iHiuaeAZZVnQJPqWOjl1hj_-EHLJfGqw7FZyvJ2Mb7g7i30MczkVf1DiiZwGEFv4HOOU0vO_flmHUe1LLYDuq4dQfjRzfOPKAm9ZpN2JJ8FgwzG2IUhKiURb_ilprhRmyssihaOY5DUXzCaCgZaXK4CZmuEsKehVqGQw-kmJz37DKf-g1laizllIARRxwqwPCTSQtKBBkWPpoFN443Czm9DOb9qdGinSYsDX6_eaSCPZwKqRADHHYczu5gOxxLIacZyLA_yt176vtNtc3xc05NuhkO3vnPtSPAXgfJGv-b8SKjWAP8jqyn6rfyaj8WES_NDh8vOCqtai30VeCzm-GEfUAx0v1_fGUm0fT_UYUZ1nPbCqO117m2nu0g8EBmBv5Xj05M8iI-EvpDDTr-VvdDMdzOxsR5RDG4fsuqxk9pzJHSKtQkiZL-DVc_wG3bBBTodTH0IuravuTAj7osLf3IhpIWw7q9qX-mZ7xo5dt7hNzGbaW1l-__r5VKmA=w956-h717-no)

![One sketch](https://lh3.googleusercontent.com/UgFtZvQWyZ40WP0MDv7MbgIswTOd4c9mBVcuG6Rti_ClBbKfz6YKDQJ1GOqQHX4b0HypwUHcHObp0rQ0uV2DqiODpyb9RE1FDWgUNhN8qynEJ96hdTTiqQRc1cI_iHaNJIHVATv1IvAexH4q04u736J4TIYCZibQMO3qwZVPQO_wE0LckA3Nznx_h4wzCe3U7_YFiNjFHx8z5x_iwQFSHeuKiQP1tgZqlMcx1emDzgp5R0u5g5gE2plhs3XRKuxgZnRadTj-Sl6dHGmcn7nb94PV_9CttVGjaTPnAd-MGBLx3RSiK_8jLgclTPjvJ0P6KC9yFXsc7rQBBxB7B48UMzgUOdJxTeUzCQOu0GH90hI5pbQ9sk0r92AZhB2Otxt0ThoaEKpAizGGN5xv3ZSEYuq7iuMds2I2trvmtYQR4S8tRs8bn-fojwtwD9ZpgxEwglWRRUdTMgo_Rk6lGSipAkYp4ZTfpEeaGinCugH4h5QeYCMJsVSATYTb8PwANHlTNFaH1hTfvf3N-KRyb1YvnIDHsBAeD38gw7R2Oy7NY5rBIimThTsP-2_mUfsnLlwTkCQbZdxdUbY0QtEuM1d2rd2o7aQkM5FWmUi4nYk6MYV43hHceWu6Ekq37-k9Cg_60KNW9ih7AtXYVdHpvKAs57rbMLTfgT1kTp_XyZPW0lE2afTFRCYVJR4xig=w956-h717-no)

---

## 3 Domain model

![Domain Model](https://lh3.googleusercontent.com/A3eL77funWFS6I46wwN5_TaeZbHyKhM3kixWq5WA_B6nHYpoE--Xn2fA72yM2fnDIz0Hb3P7GPkPmY8jo4TXA_Pq8hffGRvCyXiJIz1DOGvZRl646T9KCsXrrVYHV_wZEcPK66-IYYuNWCH1jY0UxO4rte7Vv1GmcT7El4Xqlq7BRv77pPBTmbs2v56cxo8zQapl1vCj0XoomAmWS_FYhjLb4F3zXvVROLD3czmKbJCpcuQuSYR6VPnbolQjsIBKniabMQkAj6tng1YfFFjRaA_U3d_a_p2fBoWYNmw86Ru4LBEKzFuF24X65vX3uQCEPAxK7lTmqxXhHOVdBCf_Z3E30uaGphDuYLuAsPOys57t9vdxhO-NxsEdfuErOnD8xsb15da3BmUPkSlq9cUU3YRyT9EZ7P_cdGguP4XPJPFeNvpDTjpzI5KgrBQVjWdRpPN-aNw9dPY_fyvaB-LG9z_eqDW-VewO8D7fVhGoLjiADFUaPAAYh1fQoHAq4iW7-AUUqNKB2NbZvsSgvpRUV8lWY_R4WJj52z0dK-g2pGZFGy5X_JA6kcLbFtIbrqQpaz3iOWVMh-2MLitiuDMSv3fTi_FAy4SR=w1919-h888)

### 3.1 Class responsibilities

**Ashley**: External framework.

**AshleyFacade**: A class that will be used for all communication with the Ashley framework.

**Game**: Class that contains the Main method and will initialize and run the entire project.

**Component**: Base class to all our components, a component is the class that holds only data, generally only a few variables, getters and setters.

**Entity**: Base class to all our entities, an entity simply holds together several components.

**System**: Base class to all our systems, a system either manipulates or uses the component data.  

**AEntityFactory**: An abstract class that will be the parent of all other entity factories. 

**Factories**: A package containing all our entity factories (for example, BuildingEntityFactory).