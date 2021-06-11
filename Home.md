Welcome to wiki for my 2021 capstone project, DDapp. 

On this wiki you'll find an overview of the app, explanations of parts of the code, and development/design documents. 

In the future this page will be linked to by another repository that will serve as my portfolio. Since I have only one project, this is essentially my portfolio in it's entirety 

## Overview

DDapp is a java based android app that seeks to let users catalogue and manage Dungeons and Dragons character sheets on their mobile device. It consists of a frontend to allow users to view, add, and delete character sheets.

As of right now the project consists of a simple recycler view to allow for testing, an incomplete Room database to hold character information, and a button that allows users to add new characters.

This project only consists of myself as designer and programmer. Sample code was used and eventually replaced from the android codelab [room with a view](https://developer.android.com/codelabs/android-room-with-a-view#0). I also pulled from previous projects that I felt didn't necessitate a place on this portfolio since they were of a lower quality than I'm comfortable displaying. 

I learned a lot through the course of this project's development about recycler views, the MVVM model, and the Room database library. I plan to continue development on this project throughout the summer of 2021

## Design documents

All design documents can be found under Master -> Documentation.

### Feature list

This document details the features that I would eventually like to include in DDapp, including an authentication method, item management, and the ability to delete or edit characters.

### Paper prototype

This is a mockup of what the app will eventually look like.

### Pictures

This folder contains the two screenshots of the two screens currently implemented.

## Frontend

The frontend consists of a recycler view fragment, a custom adapter class, a custom view model, and a custom view holder.

### MainActivity

The main activity for DDapp primarily exists to pass context to, and direct the user to, the RecyclerViewFragment and NewCharacterActivity. OnCreate the recyclerview fragment is loaded by a fragment manager. The only other elements are the placeholder top bar and a FAB to allow the user to add new characters.

### RecyclerViewFragment 

This fragment hosts a recycler view for displaying data from the Room database. onCreateView is used to inflate the view, find a reference to the recycler_view_frag.xml file, set a layout manager, and custom adapter class.

### CharacterAdapter

This adapter class serves to populate the recycler view with data from the Room database. It requires a CharacteRepository instance as a parameter in order to be able to pull data from the RoomDB. The Adapter then calls CharacterRepository.getAllCharacters.get(position) in OnBindViewHolder to populate the recycler view.

### DetailsViewModel

This class facilitates communication between the NewCharacter activity, the recyclerView fragment, and the RoomDB repository.

## Backend

The backend consists of a Character Room entity class, a DAO, a Repository, and a RoomDatabase class.

### Character

This entity class serves to create the character table, define the schema of the table, provide get methods, and populate the database with initial data.

### CharacterDAO 

This class is used to insert and delete entries from the character table

### CharacterRepository

This class is used to pass information from the database to the recycler view. In the future it will also be responsible for sending data to the database as well.

### RoomDB

This RoomDatabase class creates a new database when the app first is opened after installation. If there is no database yet, Character.populate is called during creation in order to populate the database. Currently it runs on the main thread since the amount of data being processed is small, but in the future the database will be built and queried on a new thread.




