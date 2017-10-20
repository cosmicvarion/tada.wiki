# Note to On-Boarding Collaborators

Welcome to the TaDa team! TaDa is a productivity Web Application that features notes and a calendar to keep track of all your scheduling needs. As a collaborator, you will have the chance to choose 1 of 4 tasks to work on for the next 2 weeks.

## The Code Base

Inside the main 'tada' source code folder, there are 3 folders: docker, flask, and UI. Depending on your task you will be working on a different section of the code base. 

The 'UI' folder contains all libraries, stylesheets, images, etc. to properly render the TaDa landing and main page. The main file to work on would be the `index.html` to make a change to the main page and the calendar specifically. When making UI changes, be aware that you must use as much Bootstrap to keep the frontend mostly uniform.

## The Tasks

Add your code reviewer as the person who make the issue.

### Colored Events

This task requires you to add an option in the calendar's `addEventModal` to change the color of the event you are creating/editing which will appear on the calendar. In the form, you may have a dropdown list to select a color (ex. 'Red','Blue','Green',etc.) which has a value of a hex color corresponding to the color. This is not strict and you may be creative if you wish to do so.

Our webpage uses a 