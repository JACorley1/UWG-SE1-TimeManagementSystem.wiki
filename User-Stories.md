# Friend Availability
As a friend, I want to be able to check availability of my friends, so that I can plan events with friends.

## Acceptance Tests
TODO

# Friend Check-ups
As a friend, I want to be able to check-up on my friends, so that I can encourage them to stay focused and avoid distractions.

## Acceptance Tests
TODO

# System Check-ups
As a user, I want the system to check with me on my progress/status, so that I stay focused and avoid distractions.

## Acceptance Tests
TODO

# Standard Events
As a user, I want assistance with standard events, so that I can plan for upcoming commitments.

## Criteria
Standard Event will have the following information:
* name (optional): freeform, number of characters in name < 60
* start-time (required): warn if start-time already past
* end-time (required): must be after start time
* location (optional): freeform
* description (optional): freeform
* attendees (optional): list of names
* visibility (required): must be one of public, private, friends-only

## Acceptance Tests
1. Given valid information is provided, when a standard event is created, the event is stored and availability is updated
2. Given some required information is missing or some provided information is invalid, when a standard event is created, the user is provided a warning and all information provided is presented to the user; the event is not stored; and availability is not updated
3. Given the start-time is a past time; all required information is provided; and all provided information (other than start-time) is correct, when a standard event is created, then a warning is provided and user is prompted to confirm before storing the event and updating availability
4. Given a warning is provided for a past start-time (see AT3 above), when the user confirms the event, then the event is created and availability is updated
5. Given a warning is provided for a past start-time (see AT3 above), when the user rejects the event, then the event information is presented to the user and the user is allowed to edit the event further; the event is not stored; and availability is not updated

# Recurring Events
As a user, I want assistance with recurring events, so that I can plan for recurring commitments.

## Acceptance Tests
TODO

# Time-Flexible Events
As a user, I want assistance managing time-flexible tasks, so that I avoid procrastinating on tasks without fixed timelines.

## Acceptance Tests
TODO

# Upcoming Event Reminder
As a user, I want to be reminded of upcoming events, so that I don't miss events and can plan/prepare as needed.

## Criteria
* Daily Reminders
* Reminder when user becomes active (max times per day set by user, at least 1/day)
* Reminder generated based on time until event (user can customize number and time these are generated) 
* small number of events is 1-5
* large number of events is 6+

## Acceptance Tests
### Daily Reminders
1. Given that I have no events upcoming for the current day, when the system generates daily reminders, then I should not get a notification.
2. Given that I have a small number of event(s) upcoming for the current day, when the system generates daily reminders, then I should get one notification for each event in the current day AND no notifications for events not in the current day.
3. Given that I have a large number of events upcoming for the current day, when the system generates daily reminders, then I should get a summary notification referring to all upcoming events in the current day AND not include events not in the current day.

### Activity-Based Reminders
_How do we determine which events are upcoming when generating reminders based on activity? use same system as daily reminders? customize based on frequency of activity reminders?_
1. Given that I have no events upcoming, when the system generates reminders, then I should not get a notification.
2. Given that I have a small number of event(s) upcoming, when the system generates reminders, then I should get one notification for each upcoming event and no notifications for events that are not upcoming.
3. Given that I have a large number of events upcoming, when the system generates reminders, then I should get a summary notification referring to all upcoming events and not include events that are not upcoming.
4. Given that the number of times per day to generate activity based reminders is >= 1, when the user updates the number of times per day to generate activity based reminders, then the following day should use the updated cap for activity-based reminders and the current day should still use the prior cap.
5. Given that the number of times per day to generate activity based reminders is < 1, when the user updates the number of times per day to generate activity based reminders, then the system should generate a descriptive error message and continue using the prior number of times per day.

### Timer-Based Reminders
TODO

# Activity Summary
As a user, I want to get a summary of my recent activities, so that I can rate how efficiently I've used my time.

## Acceptance Tests
TODO