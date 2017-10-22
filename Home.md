Welcome to the TaDa wiki!

<br>

# User Stories
### MVP
<ul>
<li>The login system with the sign-in section is given to the user, and the user can access the web application after the authentication through Google sign-in.</li>
<li>Upon login, the user will be greeted with the website page. From here, the user will be able to create notes which appear as boxes on the left side and add calendar events to the calendar on the right side.</li>
<li>When the user re-enters the application, the saved notes and events from the web server database will appear to the user.</li>
<li>In the left of the partitioned screen, the user interface for notes is presented to the user. When the user creates the note, note boxes appear for the user to write the text.</li>
<li>In the right side of the screen, the calendar is shown to the user and user is allowed to add the event, including its detailed description, time, and location. Since the space for each day is limited, the simplified view with the event title is initially shown and once the user clicks the specific day, the modal appears to show all events with description, time, and location.</li>
</ul>

### Add-on Features
<ul>

<li>The user will be able to color notes and events when creating or after by using a dropdown for color selection.</li>
<li>The user can schedule a repeated event, e.g., a class over a number of days or weeks by checking a “Repeat Event” checkbox and end date for repeating.</li>
<li>The contents in the note can be automatically transferred into the calendar if the user specifies the date.
User can switch from calendar view to weekly view and see a detailed weekly schedule by pressing a button above the partitioned screen for the calendar.</li>
<li>Once the user accepts the voice control permission request, the user can use voice to add an event followed by a fixed commands, such as “TaDa”, “add”, “calendar”, or “note”. For instance, the user can say, “TaDa, add the beer parade to the calendar on September 23rd, 2017”. Also, the application can inform the user upon his/her request, such as “TaDa, what event do I have for this Tuesday?”</li>
<li>Web application will request the user permission for GPS, and once the user agrees, the application automatically calculates the approximate travel time from the current user location to the final location that is defined in the calendar event.</li>
<li>On the top of the main window, a warning modal alerts the upcoming events.</li>
<li>In the login page, the user can reset the password by clicking a “Forgot Password” link, which sends an arbitrary password to the user’s email account. After the user is accessed to his/her account, the user can change the password.</li>
<li>User can change default color scheme in website settings.</li>
</ul>

<br>

# Team Roles
<ul>
<li>Keith Carolus - AWS server configuration, administration, and security, architectural and interface design and abstraction, support in all areas as needed</li>
<li>Kun Woo Cho - Frontend and backend development for lists, GPS and voice add-on features</li>
<li>Robert Rosenthal - Database, server side scripting, 404 not found page, memes</li>
<li>Simran Singh - Frontend and backend development for calendar, list and calendar integration add-on feature</li>
</ul>
