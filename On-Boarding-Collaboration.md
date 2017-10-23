# Note to On-Boarding Collaborators

Welcome to the TaDa team! TaDa is a productivity Web Application that features notes and a calendar to keep track of all your scheduling needs. As a collaborator, you will have the chance to work on 1 of 4 tasks for the next 2 weeks.

## How it Works

Our web application is implemented with Flask, Mongo db, and our frontend is written in Javascript, CSS, and HTML. For the frontend to communicate with the backend, the only thing you need to do is send a JSON. Likewise, the backend will always return a JSON which you can parse through on the frontend. (Examples of both can be found in the code base)

## The Code Base

Inside the main 'tada' source code folder, there are 3 folders: docker, flask, and UI. All tasks require you to work in the UI folder so ignore the other two. Depending on your task, you will be working on a different section of the code base. 

The 'UI' folder contains all libraries, stylesheets, images, etc. to properly render the TaDa landing and main page. The main file to work on would be the `index.html` to make a change to the main page and the calendar specifically. The calendar is made from a library called [FullCalendar](https://fullcalendar.io/). If your task requires making changes to the calendar, it would be very helpful to read the documentation on this site. If your task includes the notes section of the website, you will be making edits to the `note.js` and `note.css` files in the tada/UI/note directory. Almost all code for the note is in `note.js`, so if you want to add a script to the note, please edit them in `note.js` instead of `index.html`. When making UI changes, be aware that you must use as much Bootstrap as you can to keep the frontend mostly uniform.

## The Tasks

As a collaborator, we would like you to follow certain protocol. For a specific issue you are assigned to, you should create a separate branch with a meaningful name. Once you are done with your task, make a pull request, put in the issue number in the description of the pull request, and make sure to add your code reviewer as the person who initially made the issue. List of tasks include: color events, color notes, multiple fields on notes, and fixing the datetimepicker in the calendar modal.

To view the JSON format the backend is looking for, visit tada/flask/setup_mongo.js

### Colored Events

This task requires you to add an option in the calendar's `addEventModal`(which appears at the bottom of `index.html`) to change the color of the event you are creating/editing which will appear on the calendar. In the modal form, you may have a dropdown list to select a color (ex. 'Red','Blue','Green',etc.) which has a value of a hex color corresponding to the color. This is not strict and you may be creative if you wish to do so. Upon pressing the 'Save' button in the modal, the event will be changed to the color selected in the dropdown menu. [This page in the FullCalendar Docs may help you.](https://fullcalendar.io/docs/event_rendering/eventColor/) The hex color should be sent to the database.

### Colored Notes

This task is similar to colored events, except we want the user to have the ability to change the colors of the notes. Specifically, we would like to make a circular button next to the delete button in each note that once a user clicks, it provides a dropdown list of pastel colors. Initially, note color will be random upon creation but should be able to change individually using the aforementioned button. You can look at the CSS code for delete button to get some ideas of how to design it. (`note.css` under tada/UI/note directory) The hex color should be sent to the database.

### Fixing datetimepicker in the Calendar Modal

Currently, when a user clicks on the 'Start Time' or 'End Time' fields on the `addEventModal`, a datetimepicker pops up. The issue is that the datetimepicker is in military time which is not preferred with most users. This task requires you to find an alternative to the military time and instead use meridian time (am, pm) in the user interface. There's freedom in how you can achieve this; you may look into what the bootstrap-datetimepicker library is capable of, or see if there's a library you can use instead of bootstrap-datetimepicker that can accommodate this. We would like you to add this functionality to the modal, and make sure that the meridian time is transparent to the rest of the code (Time appears correctly on the calendar, modal is properly repopulated upon editing, time stored in database, etc.)

### Multiple Fields on Notes

Other than the title on notes, we would like to add another field for date and time and support for multiple text fields. The date and time field would be placed under the title field. The format of date and time for this field must be fixed and identical to the format in the Calendar UI. Also, it would be good if datetimepicker modal can be implemented in this field as it is used in Calendar UI. The reason behind this is that we will later be implementing the automatic transfer from the note event to the calendar event. The support for multiple text fields already exists in the backend, JS just needs to be written to intuitively add more text fields. 

---
If you have any questions on the above, please don't hesitate to contact us on the [TaDa Public Ryver Channel](https://cseub.ryver.com/index.html#forums/1157294/chat). Make sure to @ team, or ssingh32, kunwooch, cosmicvarion, and Robert_R so that we get a notification.

We look forward to working with you!