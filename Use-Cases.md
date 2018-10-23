# Use Case Diagram
![Rough Whiteboard Snapshot](https://github.com/JACorley1/UWG-SE1-TimeManagementSystem/blob/master/images/use-case-diagram.jpeg)

# Use Case Scenarios

## Create Event
### Context 
Create Event Interface is Open.

### Scenario
**Primary**
1. User inputs all valid information for event
2. User submits information
3. System presents preview of event
* indicate all user information
* indicate any conflicting events
4. System requests user confirmation
5. User confirms event details
6. System adds event
7. System **updates availability**

**Invalid/Missing Information**
1. User inputs some invalid (incorrect or missing) information for event
2. User submits information
3. System indicates all invalid information
4. System returns user to Create Event Interface

**User Does Not Confirm Event** 
1. User inputs all valid information for event
2. User submits information
3. System presents preview of event
* indicate all user information
* indicate any conflicting events
4. System requests user confirmation
5. User cancels event add
6. System discards event information
7. System exits the Create Event Interface

## Delete Event
### Context 
TODO

### Scenario
TODO

## Update Event
### Context 
TODO

### Scenario
TODO

## Update Availability
### Context 
TODO

### Scenario
TODO

## Check Notifications
### Context 
TODO

### Scenario
TODO

## View Activity Summary
### Context 
TODO

### Scenario
TODO

## Add Friend
### Context 
TODO

### Scenario
TODO

## Delete Friend
### Context 
TODO

### Scenario
TODO

## View Friend Availability
### Context 
TODO

### Scenario
TODO

## Check-up On Friend
### Context 
TODO

### Scenario
TODO

## Generate Reminder
### Context 
TODO

### Scenario
TODO

## Check-up On User
### Context 
TODO

### Scenario
TODO