# **Nutrition Tracker - CSCI 150 Fall 2020 Project**

## Introduction
### 1.1 Purpose
This is a desktop application that allows users to track their calorie intake for the day and live a healthy lifestyle. This wiki serves as a collection of information about the application on what it does and what is the purpose of the application. These requirements are used to develop the application more and set out the priorities that should be followed during development.
### 1.2 Scope
It is a program that is designed for everyone who wants to  keep track of their daily nutrition intake or live a healthy life in general. Because of the fact that many people benefit from a healthy lifestyle. This application serves as a daily nutritional intake reminder as well as calculating your Basal Metabolic Rate or BMR. (fill name) provides various datasets about food calories, daily calorie intake, and diet recommendations. 
	Every user needs to make a profile and type in their basic information such as age, weight, height, gender, allergies, etc. which is going to be stored in the database server. After filling in their basic information, the application will calculate the best diet and how much calorie intake the person will need for the day, it helps the person to maintain a healthy diet. The server database stores a lot of food information based on a real database.
## Description
### 2.1 Components
There are two main components to this project the client and the database
### 2.2 The Client
The client will be a downloaded application that communicates with the database once logged in to retrieve user specific preferences and information. It will retrieve their personal info and can be used to update it as well while also containing the different features of the program. This will primarily be written in C# to best suit the needs of our program for ease and functionality. The client will be the interactive part for users which will update information as they input, and will control everything that goes on around it.
### 2.3 The Database
The database contains the user information that will allow users to authenticate with the program and to access the nutritional features in the application. The database will remember user entries for what the user ate that day and can later retrieve that information for calculations. The database will have all of the users information from height, weight, gender, and food allergies. These later will be used for displaying food items that meet the users needs.
(add example tables of how data will be stored)
Requirements
### 3.1 UI Requirements
_Main Window:_ following download of the program a window must be displayed to the user for them to see a UI. This will be in the form of a Login/Create account page. Here the user can create a username and password which will be encrypted and saved to the database.
Requires connection to the database to access and store account information
Home page/Dashboard: Users should be able to see their progress graphs on this page along with their set goals and promoted recipes.
First time accounts should be prompted to complete an evaluation quiz to complete their accounts
User Account Page: Users should be able to view their entered data: age, weight, height, BMI, BMR.
Search: Users can search for recipes.
