# Installation

-   To use the application, head over to http://www.easy-meet-w21project.com/ (it may take a bit to start if it hasn’t been accessed in a while. If the browser says the page didn't send data, try refreshing).

# Use Instructions

-   ## Primary User: Sending Invitations & sharing schedules

    Log in with your Google account to sync your calendar with the application.
    Once you’ve done that, you can send an invitation to someone.

    ## 1. Login

    -   Click on the Login button on the top left corner of the page to log in with your Google account.

    ![login](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Beginning%20HomePage.png?raw=true)

    -   The Google login page will pop up and ask for your google email and password to log in.

    ![Signin with google](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Signup.png?raw=true)

    -   If this is a first-time login, the following step for syncing your calendar is required.

    ## 2. Sync Calendar

    -   If this is a first-time login, it will first verify if you want to give the website permission to access your account for safety.
    -   Since our application has not been verified by Google, we need to whitelist our users' emails on our google developer console before they can actually run the app properly.
    -   If anyone wants to use/test our project, please reach us out using the following email to get whitelisted: easy.meet.21@gmail.com.
    -   Keerti and Doruk's emails are whitelisted already so they are free to test our project.
        ![test users](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Signin.png?raw=true)

    -   Click "Continue"

    ![Verify App](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Click%20Question.png?raw=true)

    -   Then it will ask you for permission to access your Google calendar.
    -   Click "Allow'

    ![agree on access Google Calendar](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Question.png?raw=true)

    -   Since we just need permission to access the calendar, just mark the last entry. (It should be automatically marked by default).
    -   Click "Allow"

    ![agree permission](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Question%20Filled.png?raw=true)

    -   After logging in, the following home page should show up.
    -   Now the login becomes logout, you will be logged out if you click on it.
    -   "Home" will direct you to the home page, which is the current page.
    -   "My Calendar" will display the synced google calendar.
    -   Since we did not implement cookies, the user will be logged out every time they refresh the page.

    ![Home page](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Loading.png?raw=true)

    ## 3. Modify your Calendar

    -   Click on "My Calendar" to view your calendar

    ![My calendar](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Result.png?raw=true)

    -   The calendar will show this week's schedule by default, but you can toggle between different days/weeks/months (depends on the display form) by clicking the left/right arrow.
    -   The calendar will display the schedule in weeks by default, but you can switch the display form to day/month by clicking the "week" on the right top corner.
    -   "Today" will direct you to the current day/week/month (also depends on the display form).

    ![today button](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Click%20History.png?raw=true)

    -   Double click on the time slot you want to add an event in.

    ![calendar](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20History.png?raw=true)

    -   Put down your event information and save.
    -   You can also click on the "X" to discard the change.

    ![modify events](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Logout.png?raw=true)

    -   Add the event successfully, your event will be shown in blue.
    -   The invitee then would see this time slot as "not available" in orange.

    ![add event](https://github.com/CS130Team/OML_GPT/blob/main/wiki_images/OML_GPT%20Beginning%20HomePage.png?raw=true)

-   ## Secondary User: Receiving Invitations & making an appointment
-   Secondary users can click the link in their email, and they’ll be directed to a page where they can see the inviter's available times without having to log in. Once they choose and fill in an available time, the inviter's calendar will be updated and the meeting will be scheduled.

# Now your appointment is completed!
