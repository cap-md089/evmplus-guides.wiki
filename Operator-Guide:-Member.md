# Event Manager Member Features
This is the group of people who are Civil Air Patrol members and would have some interest in understanding about or participating in events.
Members use the system to view event details and to indicate intent in participating in events by signing up.
Members have permissions to view information and sign up for events when signed into the system via authenticated login.

# Quick Links
* [Sign In](#sign-in)
* [View Cadet promotion information](#view-cadet-promotion-information)
* [View Team information](#view-team-information)
* [View calendar member content](#view-calendar-member-content)
* [View event member content](#view-event-member-content)
* [Event debrief function](#event-debrief-function)
* [Sign up for event](#sign-up-for-event)
* [Modify sign up information](#modify-sign-up-information)
* [Download form as indicated in event information](#download-form-as-indicated-in-event-information)
* [View event list](#view-event-list)
* [View attendance](#view-attendance)
* [Manage duty positions](#manage-duty-positions)
* [Indicate absence](#indicate-absence)


## Sign in
### Much of the dynamic site content is specific to particular roles, permissions, or individual achievements.  To access that content a member must have an Event Manager account (click [here](https://github.com/cap-md089/evmplus-guides/wiki/Establish-Account) for instructions on establishing an account) and be signed into the website.
1. Browse to a unit page (ie: https://md.events.md.cap.gov or https://stmarys.events.md.cap.gov) and click on "Sign in"
    * ![Sign In](https://github.com/cap-md089/evmplus-guides/blob/master/files/01_b_SignIn.png)

2. On the sign in page, enter your Username and Password, check the "I'm not a robot" reCAPTCHA checkbox, and click the "SIGN IN" button
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_a_SignInPage.png)

3. If your login is rejected, browse to the [Recovering login credentials](https://github.com/cap-md089/evmplus-guides/wiki/Establish-Account#recovering-login-credentials) page for instructions.
#### [Quick Links](#quick-links)

## View Cadet promotion information
### Cadets are provided with specific information on their home page to facilitate their progression through the CAP leadership program.  This content is not displayed for senior members.
1. Sign in.
2. Cadets only will be presented with promotion requirements.  This presentation is dynamically generated based on eServices data for the cadet signed in.  
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_b_PromotionRequirements.png)

3. Each cadet's presentation includes lots of helpful information to inform them of what they need to do to promote, including links to resources specific to the cadet's current achievement.  If a cadet has completed a promotion requirement (as documented in eServices) it is reflected in this presentation.  eServices information for all of Maryland Wing is refreshed in Event Manager every evening at approximately midnight EST.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_c_PromotionRequirements.png)
#### [Quick Links](#quick-links)

## View team information
### Authenticated members may access information about subgroups of the unit, designated as teams.  Team membership for most teams is managed by unit personnel designated as a 'Manager' or 'Administrator'.  The "Cadet Staff" team is automatically populated based on Cadet Duty assignments made in eServices.
1. Sign in.
2. Click on 'Team list' in the left hand navigation menu.  
    * ![Team list link](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_a1_Teamlist.png)

3. The unit team list is displayed.  Each team listing on this page includes the team name hyperlink (highlighted by the red arrow below), the team description, and the number of members of the team.  Click on the team name hyperlink to view details on team membership.
    * ![Team list page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_a3_CadetStaffTeam.png)

4. Team list details for the Cadet Staff team are displayed in the image below.  This page shows the team title, team description, Senior Member mentor/lead, Cadet lead (if assigned), and the names of the team members.  For the auto-generated Cadet Staff team, Cadet duty positions, as assigned in eServices, are also displayed.
    * ![Cadet Staff team list](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_a4_CadetStaffTeamList.png)

5. Email address information for a team is accessible by clicking the "Team contact info" link.  This will navigate to the email selector page, pre-filtered to only include those members of the team currently being viewed.
    * ![Team contact info link](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_a5_CadetStaffTeamListLink.png)

#### [Quick Links](#quick-links)

## View calendar member content
### Authenticated members are potentially presented with additional events on the Event Manager calendar, if they are assigned specific eServices duty position(s) or they are assigned certain Event Manager permission level(s) as indicated below.
1. Sign in.
2. Click on the "CALENDAR" tab.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_d_CalendarMemberView.png)

3. Events are color-coded to indicate their status.
    1. Teal = Tentative ![Tentative Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/02_c_TentativeEvent.png)
    2. Dark Blue = Confirmed or Complete ![Confirmed Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/02_d_ConfirmedEvent.png)
    3. Light Blue = Information Only ![Informational Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/02_e_InformationalEvent.png)
    4. Red = Cancelled ![Cancelled Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/02_f_CancelledEvent.png)
    5. Green = Team Event ![Team Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/02_g_TeamEvent.png)
    6. Striped Dark Green = Draft Event [Note 1] ![Draft Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_e_DraftEvent.png)
    7. Striped Light Green = Draft Team Event [Note 1] ![Draft Team Event](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_f_DraftTeamEvent.png)

[Note 1]: Draft Events are only displayed on the Event Manager calendar (not on the Google calendar), and only displayed when the member is signed in and one of the following conditions is met:
* Conditions:
    * Member is assigned one of the following duty positions in eServices (all draft events are displayed)
        * Operations Officer
        * Activities Officer
        * Squadron Activities Officer
        * Cadet Operations Officer
        * Cadet Operations NCO
        * Cadet Activities Officer
        * Cadet Activities NCO
    * Permission level for the signed in member is set to manager or admin (all draft events are displayed)
    * Custom permission level for the signed in member for manage events is set to "Full" (all draft events are displayed)
    * Custom permission level for the signed in member for manage events is set to "Add draft events" (only draft events created by the member signed in are displayed)
    * The signed in member is assigned as a POC for a specific event (displays only that draft event, not all draft events)
#### [Quick Links](#quick-links)

## View event member content
### There are several sections of event information that are not displayed to the public but which are displayed to authenticated members (signed in).
1. Public information for an event is displayed as shown below:
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_g_SignedOut.png)

2. That same event is displayed below, but with a member signed in.  Additional information is highlighted. (not all elements are presented for all events, based on event item content).  This depicts what is displayed before an event occurs.
* Submit public or private debrief
* Member only comments
* Point of Contact email and phone
* One-click sign-up
* Member (Attendance) Sign-ups
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_h_SignedIn.png)
#### [Quick Links](#quick-links)

## Event debrief function
### Upon completion of an event, Event Manager enables members to provide feedback to improve future events.
1. Sign in.
2. Browse to the event of interest using the unit Event Manager calendar page or a link sent via email or other message.  
3. After an event drop off time has passed or the event status is set to "Cancelled" a link is displayed to allow for collection of debrief items. 
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_h1_DebriefLink.png)

4. Each debrief item visibility may be indicated when submitted.  Items marked as "Managers Only" will only be displayed to designated Points of Contact or those with Manager permission on the site.  Items marked as "All Members" will be displayed to anyone signed into the site.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_h2_DebriefPopup.png)

5. Debrief items are displayed to the appropriate audience (all members, or only managers/POCs).
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_h3_DebriefDisplay.png)
#### [Quick Links](#quick-links)

## Sign up for event
### When signed in, members may easily indicate their intent to participate (or to not participate) in an event by simply clicking the "SIGN UP" button.  Grade, Name, CAPID, Contact information, Unit, Unit Commander, and other eServices information is already present in the event manager and made available to event organizers without having to reenter it for every event.
1. Sign in.
2. Browse to the event of interest using the unit EvMPlus calendar page or a link sent via email or other message.  
3. Type in any amplifying information in the Comments text box.
4. Click "SIGN UP".
5. That's it!!  You're registered for an event.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_i_SignedIn.png)
#### [Quick Links](#quick-links)

## Modify sign up information
### Situations change which may necessitate a change of plan regarding intended participation in an event.  Indicating this change in Event Manager is an easy process outlined below.
1. Sign in.
2. Browse to the event of interest using the unit EvMPlus calendar page or a link sent via email or other message.  
3. Type in any amplifying information in the Comments text box.
4. Update attendance status if desired
5. Click "UPDATE INFORMATION"
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_j_UpdateInformation.png)
#### [Quick Links](#quick-links)

## Download form as indicated in event information
### Some events require forms or paperwork in order to participate.  Those items may be indicated for each individual event and some of them have links associated with them in EvMPlus.  Some forms (such as CAPF 60-80) are automatically filled with pertinent event and possibly member information.
1. Sign in.
2. Browse to the event of interest using the unit EvMPlus calendar page or a link sent via email or other message.  
3. If form link present, click on form name.  Example presented below:
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_k_RequiredForms.png)

4. Sample auto-filled CAPF 60-80 is presented here:
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_l_CAPF6080.png)
#### [Quick Links](#quick-links)

## View event list
### The event list is a view which presents all events in a tabular format with links to view the event.
1. Sign in.
2. Click on the "ADMINISTRATION" tab, then click on "Event List".
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_n_AdminEventList.png)

3. The Event List page is shown below.  The event number in the left column is a quick link to view the event details.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_o_EventList.png)
#### [Quick Links](#quick-links)

## View attendance
### Member attendance can be recorded in EvMPlus and then reports may be generated based on the attendance data contained.
1. Sign in.
2. Click on the "ADMINISTRATION" tab, then click on "View Attendance".
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_p_AdminViewAttendance.png)

3. The member View Attendance page is displayed below.  The initial view displays all attendance records for a member.  A date range filter may be applied to provide information on a particular date range of interest (for example, a calendar year or award period).  Table information may be copied and pasted into a spreadsheet for further calculations.  A link to view event details is provided for each event listed.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_q_ViewAttendance.png)
#### [Quick Links](#quick-links)

## Manage duty positions
### This function displays any temporary duty positions assigned to the member within the EvMPlus site.  This does not indicate any duty positions assigned via eServices.
1. Sign in.
2. Click on the "ADMINISTRATION" tab, then click on "Manage duty positions".
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_r_AdminManageDutyPositions.png)

3. The Manage duty positions page is displayed below.  Temporary duty positions, if any are assigned, are listed here.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_s_DutyPositions.png)
#### [Quick Links](#quick-links)

## Indicate absence
### This function allows members to indicate any periods where they are unavailable for CAP duties.
1. Sign in.
2. Click on the "ADMINISTRATION" tab, select the date of your planned return, add any amplifying information in the text box, and click the "SUBMIT" button.
    * ![Sign In Page](https://github.com/cap-md089/evmplus-guides/blob/master/files/03_t_Absent.png)
#### [Quick Links](#quick-links)
