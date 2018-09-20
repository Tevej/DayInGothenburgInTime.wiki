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

Our user stories can be found in the storyboard under the project tab in the github repository.

### 2.2 User Interface

![Initial User Interface Sketch](https://lh3.googleusercontent.com/6x6qPHh29CY4fU1a4qvuzWVFejRle9cPjJLVwIIpeD-wyL78-fyD_T3io8W5ETfGh-gFpWe9Ub8QFepiZ578bq-F9HoWLyRVuqSQ31TZ9goanNwiEaeg7Wx2xeuOaDRp59gHUj3NRWR-uxKdK7iLGk6T59yM7TP0vf5qYPn9K3tL5e9bnQzG70-swFPCB5iHiuaeAZZVnQJPqWOjl1hj_-EHLJfGqw7FZyvJ2Mb7g7i30MczkVf1DiiZwGEFv4HOOU0vO_flmHUe1LLYDuq4dQfjRzfOPKAm9ZpN2JJ8FgwzG2IUhKiURb_ilprhRmyssihaOY5DUXzCaCgZaXK4CZmuEsKehVqGQw-kmJz37DKf-g1laizllIARRxwqwPCTSQtKBBkWPpoFN443Czm9DOb9qdGinSYsDX6_eaSCPZwKqRADHHYczu5gOxxLIacZyLA_yt176vtNtc3xc05NuhkO3vnPtSPAXgfJGv-b8SKjWAP8jqyn6rfyaj8WES_NDh8vOCqtai30VeCzm-GEfUAx0v1_fGUm0fT_UYUZ1nPbCqO117m2nu0g8EBmBv5Xj05M8iI-EvpDDTr-VvdDMdzOxsR5RDG4fsuqxk9pzJHSKtQkiZL-DVc_wG3bBBTodTH0IuravuTAj7osLf3IhpIWw7q9qX-mZ7xo5dt7hNzGbaW1l-__r5VKmA=w956-h717-no)

![One sketch](https://lh3.googleusercontent.com/UgFtZvQWyZ40WP0MDv7MbgIswTOd4c9mBVcuG6Rti_ClBbKfz6YKDQJ1GOqQHX4b0HypwUHcHObp0rQ0uV2DqiODpyb9RE1FDWgUNhN8qynEJ96hdTTiqQRc1cI_iHaNJIHVATv1IvAexH4q04u736J4TIYCZibQMO3qwZVPQO_wE0LckA3Nznx_h4wzCe3U7_YFiNjFHx8z5x_iwQFSHeuKiQP1tgZqlMcx1emDzgp5R0u5g5gE2plhs3XRKuxgZnRadTj-Sl6dHGmcn7nb94PV_9CttVGjaTPnAd-MGBLx3RSiK_8jLgclTPjvJ0P6KC9yFXsc7rQBBxB7B48UMzgUOdJxTeUzCQOu0GH90hI5pbQ9sk0r92AZhB2Otxt0ThoaEKpAizGGN5xv3ZSEYuq7iuMds2I2trvmtYQR4S8tRs8bn-fojwtwD9ZpgxEwglWRRUdTMgo_Rk6lGSipAkYp4ZTfpEeaGinCugH4h5QeYCMJsVSATYTb8PwANHlTNFaH1hTfvf3N-KRyb1YvnIDHsBAeD38gw7R2Oy7NY5rBIimThTsP-2_mUfsnLlwTkCQbZdxdUbY0QtEuM1d2rd2o7aQkM5FWmUi4nYk6MYV43hHceWu6Ekq37-k9Cg_60KNW9ih7AtXYVdHpvKAs57rbMLTfgT1kTp_XyZPW0lE2afTFRCYVJR4xig=w956-h717-no)

---

## 3 Domain model

![Domain Model](https://lh3.googleusercontent.com/HDLAlh3zcsAy7mm0gdEDdOTfLLpTqtxomgzNkqtMhJdyO8GHssemNdI-xsc8z6Ok81-g8MczUKogEFmcpdQQNaHXjrMPUM42SmG7gsZ9ZqHoQV6GX0fKfpQ1L6BX2Sk3yeO6ovJvVlKrTUDwdlWZrpTFYWziyn9ccnPpREf6Y1pBhXJBbYiuFW_GVsiITypGVHyRynbqxdUdGIzRaIX-VrcKsfKwq7JEhZUKN2bXT-nkDilLI5o435C3TASXyIzDPBocJ7KaodDqHcTkGxqPFUM5GvI_qnmh6tTGSacIjece7qkxkqFiHqkiV71Yq-XeGXmyM94AV_31V6cO1qm0H2MHyes8H_wARXTYYPDej_hvSit2Tt9WYUDfEVxpdKygP7s87XTPnDoB9iCcO0h9QEjMx6wJ5hVy_qG7UdkeZH5VUpWHYzyOGRqsdbhqxh8DJEkPvlZacHqX0PkmCxGGaqwwj2LoB4GeVh5KU7qoZdK7L3M6--JiYj3xgtSht6fykFciQpvyEHWpY6CfzbkYnl1J5-Edy0H0Jk88Pu-4AJhJfU1PUybQbSU8nhCr8IJeSEki_itw-sC5avuvPQpPt4ImvpJWzynFXfggLlt0I1GZm39jq9u8VqWRejv2IxuWXQG-8rz1on8v7oPPsv_7iAsxuPx2DrrmV38NTjP4g7ZOOq_DQC34ETDNFw=w960-h720-no)

### 3.1 Class responsibilities

**Ashley**: External framework.

**AshleyFacade**: A class that will be used for all communication with the Ashley framework.

**Game**: Class that contains main method and will initialize and run the entire project.

**Component**: Base class to all our components, a component is the class that holds only data, generally only a few variables, getters and setters.

**Entity**: Base class to all our entities, an entity simply holds together several components.

**System**: Base class to all our systems, a system either manipulates or uses the component data.  

**AEntityFactory**: An abstract class that will be the parent of all other entity factories. 

**Factories**: A package containing all our entity factories (for example, BuildingEntityFactory).



Hejsan, får vi merge-konflikt nu??