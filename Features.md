## Landing Page
1. The landing page '/' contains four sections vertically aligned.
2. Section 1 had a title and intro text on the left and an infographic on the right.
3. Section 2 had a subtitle and caption centered on the page.
4. Section 3 had three columns each with an icon, link with an underline, a pointer cursor when the mouse rolls over it, and a caption.
5. Section 3's first column has a link with the text "See all groups".
6. Section 3's second column had a link with the text "Find an Event".
7. Section 3's third column has a link with the text "Start a group".
    - If the user is not logged in, then the link id disabled - light grey text with no rollover or click events.
8. Section 4 had a "Join Meetup" button center horizontally.
    - If the user is logged in, then the button doesn't appear.

## View List of All Groups
1. There are two ways to get to the group list page:
    1. On the home page, click the "Gee all groups" link in Section 2.
    2. On any page, open the user drop down menu and click on the "View Groups" menu option.
2. The group list page should contain two headers: a grey header with the text of "Events" and an underlined teal header with the text of "Groups".
3. The group list page should contain a caption of "Groups in Showup"
4. The group list page should contain a list of all the groups.
5. Each item in the list of groups should contain:
    1. Thumbnail image
    2. Name
    3. Location
    4. Description
    5. Number of events followed by the label "events" and the text of "Public or Private"
6. The should be a centered dot between the number of events and the "Public"/"Private" text.
7. Each item in the list of groups should have a pointer cursor on rollover anywhere on the list item.
8. A horizontal line should be between each of the items in in the group list.

## View Group Details
1. If the user clicks anywhere on the group item in the group list page, the user should be navigated to the group's detail page.
2. A group's details page should include:
    1. Breadcrumb link to return to the groups list
    2. The group's image
    3. The group's name
    4. The group's location
    5. The number of events followed.
    6. The group type ("Public"/"Private")
    7. The organizer
    8. A "Join this group" button (red background)
    9. A "What we're about" heading
    10. The group's description
    11. A list of all the group's events.
3. There should be a centered dot between the number of events and the event type ("Public"/"Private")
4. The organizer on the group details page should be a label of "Organized by" followed by the first and last name of the user who created the group.
5. On the group details page, if the current user is logged-in but did NOT create the group, there should be a red "Join this group" button.
6. On the group details page, if the current user is NOT logged-in, the "Join the group" button should be hidden.
7. On the group details page, if the current user is logged-in and is the group's creator the "Join the group" button should be hidden.
8. When the "Join the group button is clicked, it should open an alert with the text "Feature coming soon".
9. On the group details page, if the current user is logged-in and created the group, there should be three buttons:
    1. Create Event
    2. Update
    3. Delete

## View Events for a Group
1. The list of events on the group details page should begin with an "Events" heading followed by the number of total events for that group in parentheses.
2. The list of events on the group details page should be ordered by date of the event with the most upcoming events at the top.
    - However, past events (events that have already happened), should always be at the bottom of the list.
3. Each item in the list of events contains:
    1. Thumbnail image on the left of the date/time
    2. start date
    3. start time
    4. title
    5. location
    6. Description below the thumbnail image of the event
4. There should be a centered dot between the start date and start time of the event.
5. Each item in the list of events should have a pointer cursor on rollover anywhere on the list item.

## View Event Details
1. If the user clicks anywhere on the event item in the group list page, the user should be navigated to the event's detail page.
2. The event's details page should include:
    1. Breadcrumb link to return to the event list page (not the group details page)
    2. The event's name
    3. The host of the event
    4. An event image
    5. An event info box
    6. a group info box
3. The event info box should include:
    1. Clock icon with "START" and "END" labels with the associated dates and times.
    2. Money icon followed by price (with a dollar sign) or "FREE" if the price is zero.
    3. a Map pin icon followed by "In person or Online
    4. A "Description" heading
    5. The event's description
4. There should be a centered dot between the start date and time and between the end date and time.
5. The user on the events page should see a label of "Hosted by" followed by the first and last name of the user that created the event.
6. On the events details page, if the current user is logged-in and created the event, there should be "Update and Delete" dark grey buttons.

## View List of All Events
1. There must be 2 ways to the to the event list page:
    1. On the home page, click "Find an event" link in section 3
    2. On any page, open the user drop down menu and click the "View Events" menu option.
2. The event list page should contain two headers:
    1. An underlined teal header with the text of "Events"
    2. A grey header with the text of "Groups"
3. The event list page should contain a caption of "Events in Showup"
4. Content of each event list item should have a pointer cursor on rollover anywhere on the list item.
5. A horizontal line should be between each of the items in the event list.
6. The list of events on the event list page should be ordered by date of the event with the most upcoming events at the top.

## Create a Group
1. The navigation bar should have a "Start a new group" link to the left of the user menu button then the current user is logged in.
2. If the user clicks anywhere on the "Start a new group" link in Section 3 of the landing page, or the navigation bar, they will be navigated to the create group form page with four sections.
3. The create group form page should have a title of "Start a new Group"
4. The first section should include:
    1. A heading of "Set you group's location"
    2. A caption of "Showup groups meet locally, in person, and online. We'll connect you with people in your area."
    3. A text input with a placeholder of "City, ST"
5. The second section should include:
    1. A heading of "What will your group's name be?"
    2. A caption of "Choose a name that will give people a clear idea of what the group is about. Feel free to get creative! You can edit this later if you change your mind."
    3. A text input with a placeholder of "What is your group name?"
5. The third section should include:
    1. A heading of "Describe the purpose of your group."
    2. A caption of "People will see this when we promote your group, but you'll be able to add to it later, too. 1. What's the purpose of the group? 2. Who should join? 3. What ill you do at your events?
   3. a text area with a placeholder of "Please write at least 30 characters."
6. The fourth section should include:
    1. A select input with a label of "Is this an in-person or online group?
        - With the options of "In Person" and "Online
    2. A select input with a label of "Is this group private or public?"
        - With options of "Private" and "Public
    3. A text input with the label of "Please add an image URL for your group below:"
        - With a placeholder of "Image Url"
7. The submit button should have the text of "Create Group"
8. Validation messages show under each field with an error if the user tries to submit an incomplete form.
9. When the group is successfully created, the user is automatically be navigated to the new group's page.
10. Navigating away and back to the create group form resets any errors and clears all the data entered.
    - It will display the default state (no errors, empty inputs, button disabled)

## Create an Event
1. If the "Create event" button on the group details page is clicked, the user should be navigated to the create event form page.
2. The create event form page should contain:
    - Title: "Create a new event for <group name>" where '<group name>' is replaced with the name of the group that the event is being created for.
3. The create event form page has a text input with a label of "What is the name of your event?" and a placeholder of "Event Name"
4. The create event form page has a select input with a label of "Is this in-person or online?"
    - With options of "In Person" and "Online"
5. The create event form page has a number input with the label of "What is the price for your event?" and a placeholder of "0".
6. The create event form page has a text input with the label of "When does your event start?" and a placeholder of "MM/DD/YYYY, HH/mm PM"
7. The create event form page has a text input with the label of "When does your event end?" and a placeholder of "MM/DD/YYYY, HH/mm PM"
8. The create event form page has a text input with a label of "Please add an image url for your event below:" and a placeholder of "Image URL"
9. The create event form page has a description text area with a label of "Please describe your event" and a placeholder of "Please include at least 30 characters.
10. The submit button should have the text of "Create Event"
11. Validation messages show under each field with an error if the user tries to submit an incomplete form.
12. When an event is successfully created, the user should automatically be navigated to the new event's detail page.
13. Navigating away and back to the create event form resets any errors and clears all data entered.
    - It displays the default state (no errors, empty inputs, and button disabled)

## Update a Group
1. Clicking "Update" on the group's detail page navigates the user to the update group form which looks the same as the create a new group form, but pre-populated with the values stored in the database for that group.
    1. The title changed to "Update your group"
    2. The submit button text changed to "Update Group."
2. Navigating to the update group form as a user who is logged-in but does not own the group or as a user who is not logged-in will not show the update group form an automatically navigate the user to the landing page.
3. When the update form submission is successful, the user is navigated to the updated group's details page.
4. The updated group's detail page should display the updated information.
    - No refresh should be necessary.

## Delete a Group
1. Clicking the "Delete" button on the group's detail page will open a confirmation modal popup window that will contain:
    1. A title "Confirm Delete"
    2. A message: "Are you sure you want to remove this group?"
    3. A red button: "Yes (Delete Group)"
    4: A grey button: "No (Keep Group)"
2. Clicking the "Delete" button on the group's detail page will now delete the group.
    - Clicking the "Yes (Delete Group)" button in the confirmation modal will delete the group.
3. After the group is deleted, it will be removed from the group list in the group list page.
    - No refresh should be necessary.
4. After the group is deleted, the user will be automatically be navigated to the group list page.

## Update an Event
1. Clicking "Update" on the event's detail page navigates the user to the update event form which looks the same as the create a new event form, but pre-populated with the values stored in the database for that event.
    1. The title changed to "Update your event"
    2. The submit button text changed to "Update Event."
2. Navigating to the update event form as a user who is logged-in but does not own the event or as a user who is not logged-in will not show the update event form an automatically navigate the user to the landing page.
3. When the update form submission is successful, the user is navigated to the updated event's details page.
4. The updated event's detail page should display the updated information.
    - No refresh should be necessary.

## Delete an Event
1. Clicking on the "Delete" button on the event's details page will open a confirmation modal popup window that should contain:
    1. A title "Confirm Delete"
    2. A message "Are you sure you want to remove this event?"
    3. A red button "Yes (Delete Event)"
    4. A grey button "No (Keep Event)"
2. Clicking the "Delete button on the event's detail page will not delete the event.
    - Clicking the "Yes (Delete Event)" button in the confirmation modal should delete the event.
3. After the event is deleted it will be removed from the event list in group's detail page and in the event list page.
    - No refresh should be necessary.
4. After an event is deleted, the use will be automatically be navigated to the group's details page for the group that was associated with the deleted event.