# GYG-hackerrannk

Build a simple Event Registration System that can manage events, participants, registrations, waitlists, and analytics.

The system should read commands from standard input and print the expected output to standard output.

Event Types

CONFERENCE
Business email is required. The email domain must contain either company or business.

WORKSHOP
The participant’s skill level must match the event’s required skill level.

WEBINAR
Anyone can register. No restriction.

Valid skill levels:

text
BEGINNER
INTERMEDIATE
ADVANCED


Commands

text
ADD_PARTICIPANT <participantId> <name> <email> <skillLevel>
CREATE_EVENT <eventId> <name> <type> <capacity> [skillLevel]
REGISTER <eventId> <participantId>
CANCEL <eventId> <participantId>
STATUS <eventId>
ANALYTICS <eventId>


Expected Outputs

ADD_PARTICIPANT

text
Participant added: <id>


Possible errors:

text
Participant already exists
Invalid skill level


CREATE_EVENT

text
Event created: <id>


Possible errors:

text
Event already exists
Invalid event type
Invalid skill level


REGISTER

text
Registered: <participantId> for <eventId>


or

text
Waitlisted: <participantId> for <eventId>


Possible errors:

text
Not found
Already registered
Business email required
Skill level mismatch


CANCEL

text
Cancelled: <participantId>


or

text
Cancelled: <participantId>. Promoted: <nextParticipantId>


or

text
Removed from waitlist: <participantId>


Possible errors:

text
Event not found
Participant not registered


STATUS

text
Event: <eventId> | Registered: <n>/<capacity> | Waitlist: <count>


ANALYTICS

text
Event: <eventId> | Fill rate: <X.X>% | Waitlist: <count>


Core Requirements

* Create events with capacity limits
* Add participants with skill levels
* Validate registration based on event type
* Prevent duplicate registration
* Add participants to waitlist when event is full
* Promote the next waitlisted participant when someone cancels
* Show event status
* Show event analytics with fill rate and waitlist count
