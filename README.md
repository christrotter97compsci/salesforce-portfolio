# salesforce-portfolio

# The custom objects made for this project.
- Volunteer
- Event
- Shift

# The fields and relationships for all objects
- Volunteer
  <img width="1678" height="777" alt="Screenshot (385)" src="https://github.com/user-attachments/assets/3c7b88f9-bf8c-49a5-ad29-82ba9e826cff" />

- Event
  <img width="1678" height="780" alt="Screenshot (386)" src="https://github.com/user-attachments/assets/a0daf57a-e04f-4766-8c56-c426cd1d159f" />

- Shift
  <img width="1649" height="761" alt="Screenshot (387)" src="https://github.com/user-attachments/assets/34626110-ac95-4573-8bef-7a168fd1df69" />

There is Master-Detail relationship between Event and Shift, and a Lookup relationship between Volunteer and Shift

# My Data Model in Schema Builder with all of the custom objects, their fields, and relationships
<img width="857" height="628" alt="Screenshot (382)" src="https://github.com/user-attachments/assets/16f7ab61-ac90-4a9c-851a-820d9384134d" />

# Volunteer Record Page Example
<img width="1129" height="629" alt="Screenshot (388)" src="https://github.com/user-attachments/assets/e34881bb-da62-4f4d-9930-c4360f87154b" />

# Profiles and Permission sets created
Profiles
- Volunteer Coordinator
- Volunteer Role

Permission Sets
- Volunteer Coordinator Permission Set
- Volunteer Role Permission Set
  
# How I adjusted the Organization-Wide Defaults
I went to "Sharing Setting" and adjusted the settings for the "Volunteer" and "Event" custom objects. I set both objects to Public Read Only for the Default Internal Access, but for the Default External Access, I set Event to "Public Read Only" and Volunteer to "Private" as those details are only internal.

# How I made the Role Hierarchy
I made two roles: Volunteer Manager and Working Volunteer. The "Volunteer Manager" reports to SVP Human Resources and "Working Volunteer" reports to the "Volunteer Manager"

# Two Sharing Rules Made
For the Event Object, I made a sharing rule called "Event Details." This rule contains the details of the event that is being coordinated and is shared with the Volunteer Manager.
For the Volunteer Object, I made a sharing rule called "How Event Task Completed." This rule shows how the volunteer completed task given to them at the event. It owned by the Working Volunteer and is shared with the Volunteer Manager.

# 2 Flows were made:
- Sign Up For A Shift (Screen Flow)
  *Work in progress

- Shift Status Update (Record-Triggered Flow)
  <img width="1898" height="901" alt="Screenshot (380)" src="https://github.com/user-attachments/assets/69ce3685-3c5e-416d-9392-bac74991e08f" />
  This flow is designed to update the status of a shift as well as emailing the coordinator if a shift is full.
  
# How I debugged a record-triggered flow
1. Deliberately broke the flow by changing the field value in the "Get The Coordinator" element to Create ID, which is the incorrect field.
2. Clicked Debug at the top, which brings up a debug panel on the left side of the screen.
3. Clicked Run at the bottom left after picking a record. Found out several things weren't going to work with this, so I had to rework the flow.
4. Added 3 new Get Record Elements, a Loop Element, and revised 2 an Update Record Element and Action Element
5. Created resource variable for the elements, which I didn't do last time.
6. When the Email action element wasn't working, I put in my own email address and it worked that way.
