

## **User**
| Responsibilities | Collaborators |
|------------------|---------------|
| Base class for users | |
| Holds permission levels | |
| Admin field is true if admin, false if not | |
| Default permission is Attendee | |

## **Administrator**
| Responsibilities | Collaborators |
|------------------|---------------|
| Extends user class with admin permissions | |

## **Event**
| Responsibilities | Collaborators |
|------------------|---------------|
| Base class for events | |
| Manage event details | |
| Track registered attendees | |
| Provide event-specific QR codes | |
| Manage schedules (sessions, speakers, timings) | |
| Hold venue information | |
| Control access based on user permissions | |
| Send notifications to attendees and organizers | |
| Handle event registration | |
| Generate reports for organizers and admins | |