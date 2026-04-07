###### CRC Cards: Separate Lists for Entrants 

- The TA suggested simplifying the CRC cards by replacing separate lists such as chosen participants and canceled participants with a single entrants list that stores each entrant’s status, such as canceled, chosen, or invited. 

- We addressed this by changing the design to use one entrant list with status values, and we reflected that change in the code. 

###### CRC Cards: Rename Place to Location 

- The TA suggested renaming `Place` to `Location`. 

- We updated this terminology in our design and reflected the same change in the codebase. 

###### CRC Cards: Remove Time Class 

- The TA noted that a separate `Time` class was unnecessary because registration start date, registration end date, and event date could all be handled as fields using built-in date libraries. 

- We addressed this by removing the unnecessary `Time` class and using built-in date handling instead. 

###### CRC Cards: Replace Topic with Tags 

- The TA suggested that `Topic` was not needed and that tags would be a better fit. A flat list of keywords would be sufficient unless category-based tags were required. 

- We addressed this by removing `Topic` and switching to a tags-based approach in our design and implementation. 

###### Backlog Clutter 

- The TA commented that the backlog appeared too cluttered. 

- As a team, we discussed this feedback and decided to keep the backlog as it was because we were actively using all of the listed items, and they were beneficial for our workflow and project organization. 

###### Button Size 

- The TA mentioned that some buttons were too big. 

- We addressed this by testing the interface on the phone and resizing buttons in the actual code where they felt too large in practice. 

###### Backlog Checkpoint Tags 

- To improve project organization and make checkpoints easier to locate, we added tags to the project backlog. 

- This makes it easier for the TA to find checkpoint-related items quickly.