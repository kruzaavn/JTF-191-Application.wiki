### Intent: 
This part of the wiki will outline the web portal framework and general use cases for development. In each of the following sections, a framework map of the possible areas for the portal have been provided. 

### Main Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20base.jpeg?raw=true)

The main structure of the portal should have a public facing brochure website, a location for recruiting information gathering, and a separate member login for access to more content.

**Recruit Signup Form:** This element would be a sub page to the main website where potential recruits put in an application with the JTF. This sets up a record that can then be used to kick off the recruit process and also unlocks the ability for the recruit to login and get info - See Recruit login section below.

**JTF in Action (Home):** This would be the landing page and brochure aspect of the site which may include recent cruise information (briefs, Status of forces, etc) along with possible photos, mission results, tacviews, etc. We could also offer a sample training module to entice new recruits to join.

**About us:** Page with who we are, history, and our values. This should cover the why we are here and why we have chosen to organize ourselves the way we have...

**JTF Doctrine (Optional):** This could be links to the public portions of what we expect - code of conduct, leadership, commitment... This could be melded into the previous pages - calling out separately for discussion on implementation. This could be restricted to recruits who have submitted an application.

**Recruit Login:** Area for recruits who have not started with us to review their application, get info on the status of their approval, and schedule the initial interview. Recruits can provide initial profile information and be provided the agreements (code of conduct, commitment, equipment and DCS module acceptance, etc.). This page would also include a request interview link or area that would allow for the initial interview. Completion here would link a recruiter to a recruit prior to acceptance to move the process forward.

**Squadron overview:** Structure overview of the JTF along with info on aircraft, liveries, squadron types, values of each squad, possible member roster, etc.

**GCI:** Real time view of one of our servers to show folks flying and our training / operational capability. This could be linked to one or several servers. To be discussed.

### Member Login Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20Login%20Main.jpeg?raw=true)

The inside portal experience would follow the framework outlined in the map above. Each of these sections will be summarized here. Details will be provided further down.

**User:** This is the area where users have access to the profile and records. This area would be restricted to each user only.

**Cruise:** This is the area that would be used to review cruise / mission info for members.

**Training:** Area for recruits to start their training journey, and would also include IP areas for training management.

**Admin:** Primary site and system administration area.

**JTF Boards:** This area will likely be the landing page for the member login area and can include stats of all kinds as a starter.

**Downloads:** Area to receive updates on liveries, mods, tools, and any other material we wish members to have locally on their local hard drives. This should be a management experience with one click downloads and updates at the byte level (only download changes rather than all).

**Forum:** This could be deployed later and may be optional. This would provide an internal portal for members to open topics or threads, share media, etc. in lieu of using Discord. Also could be synchronized with Discord to integrate portal and Discord. Needs investigation and some thought on how this could be implemented sometime in the future.

Once a recruit has been accepted to the JTF (app in, acceptance of code, and a successful interview), their record would convert to a member of the JTF (as a recruit), and they would be given access to the internal portion of the portal.

This initial experience would include the following sections - 
* User
* Training
* JTF Boards
* Downloads
* Forum (Optional)

Once recruits complete their initial pilot training (Graduation 1), they would get access to the Cruise folder to be able to start participating in cruise missions.

Each area may have rights or roles assigned to restrict functionality. As seen in the graphic above, and in other sections below, users would automatically be granted privileges to see base functions and their profile information. In the graphic, the 'self' role is noted as (R0).

### User Area Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20User.jpeg?raw=true)


### Cruise Area Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20Cruise.jpeg?raw=true)


### Training Area Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20Training.jpeg?raw=true)


### Admin Area Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20Admin.jpeg?raw=true)


### JTF Boards Area Structure:

This will likely be the landing page after login.

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20JTF%20Boards.jpeg?raw=true)


### Download and Forum Area Structure:

![](https://github.com/kruzaavn/JTF-191-Application/blob/master/Docs/191%20Portal%20Maps/191%20Downloads.jpeg?raw=true)


### Other thoughts / Updates for later:

Server deployment area for members - logic to spin up one of n number of cloud instances of DCS dedicated server with a miz file for a 2-4 hour flight block for group sizes of up to 16 aircraft. Should include the ability to:
* Choose a predefined or upload a mission via the web frame
* Get a default password  or change the password for each session
* Choose if the mission should start immediately or pause until players join
* Include SRS and Tacview for users to get radios and create their own tacviews of the flight
* Automatically get assigned a DCS login for deployment as a public server with a password
