# 6. CRC CARDS
## 1. Entrant

| Responsibilities | Collaborators |
|---|---|
| Store personal info (name, email, optional phone number) (US 01.02.01) | Event |
| Update personal info (US 01.02.02) | Profile |
| Delete own account/profile (US 01.02.04) | Database Manager |
| Store device ID for identification (US 01.07.01) | Notification Service |
| Store notification preference (opt-in/opt-out) (US 01.04.03) | |
| Keep event history (registered events and selection outcomes) (US 01.02.03) | |
| Keep list of currently joined waiting lists | |

---

## 2. Profile

| Responsibilities | Collaborators |
|---|---|
| Display entrant's personal information | Entrant |
| Allow entrant to add personal info (name, email, phone) (US 01.02.01) | Database Manager |
| Allow entrant to edit personal info (US 01.02.02) | |
| Allow entrant to delete their profile (US 01.02.04) | |
| Display event history (registered events and outcomes) (US 01.02.03) | |
| Allow entrant to toggle notification preferences (US 01.04.03) | |

---

## 3. Event

| Responsibilities | Collaborators |
|---|---|
| Keep event info (name, description, price) | Waiting List |
| Keep Place (location) | Chosen Participants List |
| Keep Time (event date/time) | Confirmed Participants List |
| Keep Topic (type of activity) | Cancelled Participants List |
| Keep event poster image (US 02.04.01) | Registration Period |
| Keep Registration Period (open/close dates) (US 02.01.04) | Place |
| Keep Waiting List | Time |
| Keep geolocation requirement boolean (US 02.02.03) | Topic |
| Keep optional max entrants for waiting list (US 02.03.01) | QR Code |
| Keep max number of winners to sample (US 02.05.02) | Organizer |
| Keep Chosen Participants List | |
| Keep Confirmed Participants List (US 02.06.03) | |
| Keep Cancelled Participants List (US 02.06.02) | |
| Generate lottery criteria/guidelines from event settings (max winners, waiting list limit, geolocation requirement) (US 01.05.05) | |

---

## 4. Registration Period

| Responsibilities | Collaborators |
|---|---|
| Keep registration start date | — |
| Keep registration end date | |
| Report whether registration is currently open or closed | |

---

## 5. Registration Period Checker

> *Client-side utility* — runs when the organizer opens their event dashboard; not a background service.

| Responsibilities | Collaborators |
|---|---|
| Check if the registration period for an event has elapsed | Registration Period |
| Enable/disable the "Draw Winners" button for the organizer accordingly | Event |
| Indicate to the organizer that the lottery can now be triggered | Organizer |

---

## 6. Waiting List

| Responsibilities | Collaborators |
|---|---|
| Keep the list of entrants interested in a specific event | Entrant |
| Add an entrant to the list (US 01.01.01) | Event |
| Remove an entrant from the list (US 01.01.02) | |
| Store the geolocation of each entrant at time of joining (US 02.02.02) | Geolocation Verifier |
| Enforce optional max entrant limit (US 02.03.01) | |
| Return total count of entrants on the list (US 01.05.04) | |

---

## 7. Chosen Participants List

| Responsibilities | Collaborators |
|---|---|
| Keep list of entrants chosen in the lottery | Entrant |

---


## 8. Confirmed Participants List

| Responsibilities | Collaborators |
|---|---|
| Keep list of entrants who accept their invitation and signed up | Entrant |

---

## 9. Cancelled Participants List

| Responsibilities | Collaborators |
|---|---|
| Keep list of entrants who declined, were cancelled, or did not sign up | Entrant |

---

## 10. Place

| Responsibilities | Collaborators |
|---|---|
| Keep the specific location/venue of an event | — |

---

## 11. Topic

| Responsibilities | Collaborators |
|---|---|
| Keep a topic/category of an event (e.g., swimming, dance, piano) | — |

---

## 12. Time

| Responsibilities | Collaborators |
|---|---|
| Keep the date and time of an event | — |

---

## 13. Event Searcher

| Responsibilities | Collaborators |
|---|---|
| Retrieve events from Database Manager | Database Manager |
| Display list of events entrant can join (US 01.01.03) | Event |
| Filter events based on interests (Topics) and availability (Time, Place) (US 01.01.04) | Topic |
| Display total entrant count on each event's waiting list (US 01.05.04) | Time |
| Signal Event Viewer to display selected event | Place |
| | Waiting List |
| | Event Viewer |

---

## 14. Event Viewer

| Responsibilities | Collaborators |
|---|---|
| Display all details of a specific event (name, description, time, place, poster, etc.) | Event |
| Display auto-generated lottery criteria/guidelines from event settings (US 01.05.05) | Waiting List |
| Allow entrant to join the waiting list (US 01.01.01, US 01.06.02) | Geolocation Verifier |
| Allow entrant to leave the waiting list (US 01.01.02) | |
| Display total entrant count on the waiting list (US 01.05.04) | |

---

## 15. Organizer

| Responsibilities | Collaborators |
|---|---|
| Create events using Event Creator/Editor (US 02.01.01) | Event Creator/Editor |
| Keep list of own created events | Event |
| View event info including all participant lists (US 02.06.01, US 02.06.02, US 02.06.03) | Entrant List Viewer |
| Signal Lottery Drawer to sample winners (US 02.05.01) | Lottery Drawer |
| Cancel entrants that did not sign up (US 02.06.04) | Notification Service |
| Signal Notification Service to send messages to entrant groups (US 02.07.01, US 02.07.02, US 02.07.03) | CSV Exporter |
| Export final enrolled entrant list as CSV (US 02.06.05) | |
| Draw replacement applicants when selected entrant cancels/rejects (US 02.05.03) | |

---

## 16. Event Creator/Editor

| Responsibilities | Collaborators |
|---|---|
| Create a new event and send it to Database Manager (US 02.01.01) | Event |
| Edit an existing event | Time |
| Create or edit a Time for the event | Place |
| Choose, create, or edit a Place (location) | Topic |
| Choose, create, or edit a Topic | Registration Period |
| Set or edit the Registration Period (US 02.01.04) | Database Manager |
| Set or edit the geolocation requirement boolean (US 02.02.03) | QR Code Generator |
| Set or edit the event poster image (US 02.04.01, US 02.04.02) | |
| Set the max number of winners to sample (US 02.05.02) | |
| Set optional max entrants on waiting list (US 02.03.01) | |
| Send event info to QR Code Generator to create promotional QR code | |
| Send event to Database Manager for persistence | |

---

## 17. Entrant List Viewer

| Responsibilities | Collaborators |
|---|---|
| Display list of entrants on the waiting list for an event (US 02.02.01) | Waiting List |
| Display list of all chosen/invited entrants (US 02.06.01) | Chosen Participants List |
| Display list of all confirmed/enrolled entrants (US 02.06.03) | Confirmed Participants List |
| Display list of all cancelled entrants (US 02.06.02) | Cancelled Participants List |
| Allow organizer to cancel entrants who did not sign up (US 02.06.04) | Map Viewer |
| Signal Map Viewer to show entrant geolocations (US 02.02.02) | Event |

---

## 18. Map Viewer

| Responsibilities | Collaborators |
|---|---|
| Display a map showing where entrants joined the waiting list from (US 02.02.02) | Waiting List |
| Plot entrant geolocations on the map | Entrant |

---

## 19. Notification Service

| Responsibilities | Collaborators |
|---|---|
| Get contact info from entrants | Entrant |
| Check if entrant has opted out of notifications (US 01.04.03) | Invitation |
| Notify entrants when they "win" the lottery (US 01.04.01, US 02.05.01) | Event |
| Notify entrants when they "lose" the lottery (US 01.04.02) | Chosen Participants List |
| Send invitations to chosen entrants (US 01.05.02) | Cancelled Participants List |
| Send notification to all entrants on waiting list (US 02.07.01) | Waiting List |
| Send notification to all selected/chosen entrants (US 02.07.02) | Notification Log |
| Send notification to all cancelled entrants (US 02.07.03) | |
| Log every notification sent (for admin review) (US 03.08.01) | |

---

## 20. Notification Log

| Responsibilities | Collaborators |
|---|---|
| Store metadata for every notification sent (sender, recipient list, timestamp, event reference) (US 03.08.01) | Notification Service |
| Allow retrieval/browsing of notification history by admin | Database Manager |
| Persist log metadata to Firebase via Database Manager | |

---

## 21. Lottery Drawer

| Responsibilities | Collaborators |
|---|---|
| Randomly sample a specified number of entrants from the waiting list (US 02.05.02) | Event |
| Add sampled entrants to the Chosen Participants List (US 02.06.01) | Waiting List |
| Re-draw a replacement entrant when a winner declines (US 01.05.01, US 02.05.03) | Chosen Participants List |
| Send winners to Notification Service for notification | Notification Service |
| | Entrant |

---

## 22. Invitation

| Responsibilities | Collaborators |
|---|---|
| Store event info for the invitation | Event |
| Allow entrant to accept the invitation → add to Confirmed Participants List (US 01.05.02) | Entrant |
| Allow entrant to decline the invitation → add to Cancelled Participants List (US 01.05.03) | Confirmed Participants List |
| Signal Lottery Drawer that entrant declined (trigger re-draw) (US 01.05.01, US 02.05.03) | Cancelled Participants List |
| | Chosen Participants List |
| | Lottery Drawer |

---

## 23. QR Code

| Responsibilities | Collaborators |
|---|---|
| Store a unique identifier linking to a specific event (US 02.01.01) | Event |

---

## 24. QR Code Generator

| Responsibilities | Collaborators |
|---|---|
| Generate a unique promotional QR code for an event (US 02.01.01) | Event |
| | QR Code |

---

## 25. QR Code Scanner

| Responsibilities | Collaborators |
|---|---|
| Scan a QR code and retrieve the linked event | QR Code |
| Signal Event Viewer to display the scanned event's details (US 01.06.01) | Event Viewer |

---

## 26. CSV Exporter

| Responsibilities | Collaborators |
|---|---|
| Export the final list of enrolled entrants to CSV format (US 02.06.05) | Confirmed Participants List |
| | Event |

---

## 27. Admin

| Responsibilities | Collaborators |
|---|---|
| Remove events (US 03.01.01) | Database Manager |
| Remove profiles (US 03.02.01) | Event Searcher |
| Remove images (US 03.03.01) | User Searcher |
| Browse events (US 03.04.01) | Image Searcher |
| Browse profiles (US 03.05.01) | Notification Log |
| Browse images (US 03.06.01) | |
| Remove organizers that violate app policy (US 03.07.01) | |
| Review logs of all notifications sent to entrants by organizers (US 03.08.01) | |

---

## 28. User Searcher

| Responsibilities | Collaborators |
|---|---|
| Retrieve user profiles from Database Manager | Database Manager |
| Allow admin to browse and view user profiles (US 03.05.01) | Entrant |
| Allow admin to search/filter users | |

---

## 29. Image Searcher

| Responsibilities | Collaborators |
|---|---|
| Retrieve images from Database Manager | Database Manager |
| Allow admin to browse uploaded images (US 03.06.01) | |
| Allow admin to remove images (US 03.03.01) | |

---

## 31. Geolocation Verifier

| Responsibilities | Collaborators |
|---|---|
| Check if the entrant's device location is within acceptable range for the event (US 02.02.03) | Event |
| Verify geolocation before allowing an entrant to join the waiting list | Waiting List |
| Reject join attempts that not meet the geolocation requirement | Entrant |

---

## 32. Database Manager

| Responsibilities | Collaborators |
|---|---|
| Hold connection to Firebase | Event |
| Add/retrieve/remove events (US 03.01.01) | Waiting List |
| Add/retrieve/remove user accounts/profiles (US 03.02.01, US 03.07.01) | Entrant |
| Add/retrieve/remove images from events (US 03.03.01) | Notification Log |
| Add/retrieve waiting lists | |
| Add/retrieve/remove places | |
| Add/retrieve/remove topics | |
| Store and retrieve notification log metadata (US 03.08.01) | |
| Return all stored events for browsing (US 03.04.01) | |
