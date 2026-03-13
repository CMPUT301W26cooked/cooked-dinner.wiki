
## 1. Entrant

| Responsibilities | Collaborators |
|---|---|
| Store personal info (name, email, optional phone number) | Event |
| Update personal info | Profile |
| Delete own account/profile | DatabaseManager |
| Store device ID for identification | NotificationService |
| Store notification preference (opt-in/opt-out) | |
| Keep event history (registered events and selection outcomes) | |
| Keep list of currently joined waiting lists | |

---

## 2. Profile

| Responsibilities | Collaborators |
|---|---|
| Display entrant's personal information | Entrant |
| Allow entrant to add personal info (name, email, phone) | DatabaseManager |
| Allow entrant to edit personal info | |
| Allow entrant to delete their profile | |
| Display event history (registered events and outcomes) | |
| Allow entrant to toggle notification preferences | |

---

## 3. Event

| Responsibilities | Collaborators |
|---|---|
| Keep event info (name, description, price) | EntrantStatusList |
| Keep location (venue/address string) | Tag |
| Keep event start/end dates as epoch fields | QRCode |
| Keep list of Tags (keywords/categories) | Organizer |
| Keep event poster image | |
| Keep registration open/close dates as epoch fields | |
| Keep EntrantStatusList (single list with entrant statuses) | |
| Keep geolocation requirement boolean | |
| Keep optional max entrants for waiting list | |
| Keep max number of winners to sample | |
| Report whether registration is currently open or closed | |
| Generate lottery criteria/guidelines from event settings (max winners, waiting list limit, geolocation requirement) | |

---

## 4. EntrantStatusList

| Responsibilities | Collaborators |
|---|---|
| Keep a single list of entrants with a status per entrant (waitlisted, invited, enrolled, cancelled) | Entrant |
| Add an entrant with status "waitlisted" | Event |
| Remove an entrant from the list | GeolocationVerifier |
| Update an entrant's status (e.g., waitlisted → invited → enrolled or cancelled) | |
| Store the geolocation of each entrant at time of joining | |
| Enforce optional max entrant limit for waitlisted entrants | |
| Return count of entrants by status | |
| Return entrants filtered by status (e.g., all invited, all enrolled, all cancelled) | |

---

## 5. Tag

| Responsibilities | Collaborators |
|---|---|
| Keep a keyword or category label for an event (e.g., "swimming", "dance", "piano") | — |
| Optionally keep a category grouping (e.g., category: "Sports", label: "swimming") | |

---

## 6. EventSearcher

| Responsibilities | Collaborators |
|---|---|
| Retrieve events from DatabaseManager | DatabaseManager |
| Display list of events entrant can join | Event |
| Filter events based on Tags and availability | Tag |
| Display total entrant count on each event's waiting list | EntrantStatusList |
| Signal EventViewer to display selected event | EventViewer |

---

## 7. EventViewer

| Responsibilities | Collaborators |
|---|---|
| Display all details of a specific event (name, description, dates, location, poster, etc.) | Event |
| Display auto-generated lottery criteria/guidelines from event settings | EntrantStatusList |
| Allow entrant to join the waiting list | GeolocationVerifier |
| Allow entrant to leave the waiting list | |
| Display total entrant count on the waiting list | |

---

## 8. Organizer

| Responsibilities | Collaborators |
|---|---|
| Create events using EventCreator | EventCreator |
| Keep list of own created events | Event |
| View event info including entrant statuses | EntrantListViewer |
| Signal LotteryDrawer to sample winners | LotteryDrawer |
| Cancel entrants that did not sign up | NotificationService |
| Signal NotificationService to send messages to entrant groups | CSVExporter |
| Export final enrolled entrant list as CSV | |
| Draw replacement applicants when selected entrant cancels/rejects | |

---

## 9. EventCreator

| Responsibilities | Collaborators |
|---|---|
| Create a new event and send it to DatabaseManager | Event |
| Edit an existing event | Tag |
| Set or edit the location (venue/address) | DatabaseManager |
| Choose or create Tags for the event | QRCodeGenerator |
| Set or edit registration open/close dates as epoch fields | |
| Set or edit event start/end dates as epoch fields | |
| Set or edit the geolocation requirement boolean | |
| Set or edit the event poster image | |
| Set the max number of winners to sample | |
| Set optional max entrants on waiting list | |
| Send event info to QRCodeGenerator to create promotional QR code | |
| Send event to DatabaseManager for persistence | |

---

## 10. EntrantListViewer

| Responsibilities | Collaborators |
|---|---|
| Display entrants filtered by status (waitlisted, invited, enrolled, cancelled) | EntrantStatusList |
| Allow organizer to cancel entrants who did not sign up | MapViewer |
| Signal MapViewer to show entrant geolocations | Event |

---

## 11. MapViewer

| Responsibilities | Collaborators |
|---|---|
| Display a map showing where entrants joined the waiting list from | EntrantStatusList |
| Plot entrant geolocations on the map | Entrant |

---

## 12. NotificationService

| Responsibilities | Collaborators |
|---|---|
| Get contact info from entrants | Entrant |
| Check if entrant has opted out of notifications | Invitation |
| Notify entrants when they "win" the lottery | Event |
| Notify entrants when they "lose" the lottery | EntrantStatusList |
| Send invitations to chosen entrants | NotificationLog |
| Send notification to all entrants by status | |
| Log every notification sent (for admin review) | |

---

## 13. NotificationLog

| Responsibilities | Collaborators |
|---|---|
| Store metadata for every notification sent (sender, recipient list, timestamp, event reference) | NotificationService |
| Allow retrieval/browsing of notification history by admin | DatabaseManager |
| Persist log metadata to Firebase via DatabaseManager | |

---

## 14. LotteryDrawer

| Responsibilities | Collaborators |
|---|---|
| Randomly sample a specified number of entrants from waitlisted entrants | Event |
| Update sampled entrants' status to "invited" | EntrantStatusList |
| Re-draw a replacement entrant when a winner declines | NotificationService |
| Send winners to NotificationService for notification | Entrant |

---

## 15. Invitation

| Responsibilities | Collaborators |
|---|---|
| Store event info for the invitation | Event |
| Allow entrant to accept the invitation → update status to "enrolled" | Entrant |
| Allow entrant to decline the invitation → update status to "cancelled" | EntrantStatusList |
| Signal LotteryDrawer that entrant declined (trigger re-draw) | LotteryDrawer |

---

## 16. QRCode

| Responsibilities | Collaborators |
|---|---|
| Store a unique identifier linking to a specific event | Event |

---

## 17. QRCodeGenerator

| Responsibilities | Collaborators |
|---|---|
| Generate a unique promotional QR code for an event | Event |
| | QRCode |

---

## 18. QRCodeScanner

| Responsibilities | Collaborators |
|---|---|
| Scan a QR code and retrieve the linked event | QRCode |
| Signal EventViewer to display the scanned event's details | EventViewer |

---

## 19. CSVExporter

| Responsibilities | Collaborators |
|---|---|
| Export the final list of enrolled entrants to CSV format | EntrantStatusList |
| | Event |

---

## 20. Admin

| Responsibilities | Collaborators |
|---|---|
| Remove events | DatabaseManager |
| Remove profiles | EventSearcher |
| Remove images | UserSearcher |
| Browse events | ImageSearcher |
| Browse profiles | NotificationLog |
| Browse images | |
| Remove organizers that violate app policy | |
| Review logs of all notifications sent to entrants by organizers | |

---

## 21. UserSearcher

| Responsibilities | Collaborators |
|---|---|
| Retrieve user profiles from DatabaseManager | DatabaseManager |
| Allow admin to browse and view user profiles | Entrant |
| Allow admin to search/filter users | |

---

## 22. ImageSearcher

| Responsibilities | Collaborators |
|---|---|
| Retrieve images from DatabaseManager | DatabaseManager |
| Allow admin to browse uploaded images | |
| Allow admin to remove images | |

---

## 23. GeolocationVerifier

| Responsibilities | Collaborators |
|---|---|
| Check if the entrant's device location is within acceptable range for the event | Event |
| Verify geolocation before allowing an entrant to join the waiting list | EntrantStatusList |
| Reject join attempts that do not meet the geolocation requirement | Entrant |

---

## 24. DatabaseManager

| Responsibilities | Collaborators |
|---|---|
| Hold connection to Firebase | Event |
| Add/retrieve/remove events | EntrantStatusList |
| Add/retrieve/remove user accounts/profiles | Entrant |
| Add/retrieve/remove images from events | NotificationLog |
| Add/retrieve entrant status lists | |
| Add/retrieve/remove tags | |
| Store and retrieve notification log metadata | |
| Return all stored events for browsing | |
