| ID  | Story | Persona | Priority | 

| US1 | Web check-in from the timetable | Hana | Must |
| US2 | Instant check-in confirmation | Hana | Must |
| US3 | Module names on the timetable | Mira | Must |
| US4 | Attended or missed, with module name | Hana | Should |
| US5 | Next class on the home screen | Hana | Should |
| US6 | Changed classes stand out | Mira | Should |
| US7 | Weekly attendance total | Hana | Could |
| US8 | Building access information | Mira | Could |
| US9 | Class type in words | Mira | Could |
| US10 | Scan the QR code in the app | Hana | Won't |
| US11 | Stay signed in | Hana | Won't |
| US12 | Timetable without Wi-Fi | Mira | Won't |


User stories are based on the personas (Hana and Mira), the interview findings, and screenshots of the current UniLeeds app. Priority uses MoSCoW: M = Must, S = Should, C = Could, W = Won't this time. Sizes will be added after estimation.

Check-in rules (from the current app): QR check-in is open from 5 minutes before a class until 5 minutes after it ends. Web check-in is a separate backup, open from the start of the class until 11 pm that day.

## Must

### US1: Web check-in from the timetable

As a student who couldn't scan the QR code in class, I want to reach web check-in straight from my timetable, so that I can still record my attendance before the 11 pm deadline.

Priority: M · Size: TBC · Evidence: interviews (web check-in link is hard to find); current app has no web check-in on the check-in screen

Acceptance criteria:

1. Given I have a class today that has started, when I open my timetable before 11 pm, then that class shows a way to check in.
2. Given I check in to today's class before 11 pm, when I submit, then the class shows as checked in.
3. Given it is after 11 pm on the day of the class, when I view that class, then check-in is closed and I'm told the deadline has passed.
4. Given a class starts more than 5 minutes from now, when I view it, then check-in isn't open yet.

### US2: Instant check-in confirmation

As a student who isn't sure her check-in worked, I want to see my check-in confirmed straight away, so that I know my attendance was recorded without refreshing the app.

Priority: M · Size: TBC · Evidence: interviews; current app needs a manual refresh before a scan appears in history

Acceptance criteria:

1. Given I have just checked in, when the page appears again, then the class shows "Checked in" and the time, without me refreshing.
2. Given I have already checked in to a class, when I try to check in again, then I'm told I've already checked in and nothing changes.
3. Given my check-in couldn't be saved, when I submit, then I see a message saying it didn't work and to try again.

### US3: Module names on the timetable

As a student who finds module codes confusing, I want my timetable to show module names, so that I know what each class is without looking the code up.

Priority: M · Size: TBC · Evidence: interviews; current timetable shows "COMP285001 - COMP285001/LEC 2/01 <16>" with no module name

Acceptance criteria:

1. Given I have classes this week, when I open my timetable, then each class shows its module name with the module code underneath.
2. Given a class has no module name recorded, when I view it, then its module code is shown instead.
3. Given a day has no classes, when I view the week, then that day says there are no classes.
4. Given a class has a long module or room name, when I view my timetable, then the full name is readable without being cut off.

## Should

### US4: Attended or missed, with module name

As a student who forgets which classes she went to, I want past classes marked as attended or missed with the module name, so that I know exactly which sessions I need to catch up on.

Priority: S · Size: TBC · Evidence: interviews; current check-in history shows only the room, and never shows missed classes

Acceptance criteria:

1. Given a class has ended and I checked in, when I view my attendance, then it shows the module name, class type and "Attended".
2. Given a class has ended and I didn't check in by 11 pm, when I view my attendance, then it shows "Missed".
3. Given a class hasn't happened yet, when I view my attendance, then it isn't marked either way.

### US5: Next class on the home screen

As a student who opens the app mainly to check in, I want my next class and its check-in on the home screen, so that I can check in without going through menus.

Priority: S · Size: TBC · Evidence: interviews (app mostly used for check-in); current home screen splits Check-in and Timetable into separate tiles

Acceptance criteria:

1. Given I have another class today, when I open the app, then the home screen shows its module name, time, room and check-in status.
2. Given check-in for that class is open, when I'm on the home screen, then I can check in from there.
3. Given I have no more classes today, when I open the app, then I'm told I have no more classes today.

### US6: Changed classes stand out

As a student who walks to campus, I want changed classes to stand out on my timetable, so that I notice a new time or room before I set off.

Priority: S · Size: TBC · Evidence: interviews (want notifications when the timetable changes)

Acceptance criteria:

1. Given a class's time or room has changed, when I view my timetable, then that class is marked "Changed" in words and shows the new details.
2. Given a class hasn't changed, when I view my timetable, then it has no change marker.

## Could

### US7: Weekly attendance total

As a student keeping track of her attendance, I want to see how many of this week's classes I've attended, so that I can tell at a glance whether I'm keeping up.

Priority: C · Size: TBC · Evidence: interviews ("if 6 classes in a week, how many did I attend")

### US8: Building access information

As a student going to an unfamiliar building, I want to see its entrances, opening hours and whether it needs a key card, so that I don't arrive at a locked or wrong door.

Priority: C · Size: TBC · Evidence: interviews

### US9: Class type in words

As a student reading her timetable, I want each class labelled as a lecture, lab or tutorial in words, so that I don't have to guess what the colour bars mean.(This os wrong it does show wether its a lecture or lab or whatever)

Priority: C · Size: TBC · Evidence: current timetable uses coloured bars with no key

## Won't (this time)

### US10: Scan the QR code in the app

As a student checking in at the start or end of class, I want to scan the class QR code inside the app, so that I don't have to switch to another app to check in. This is wrong, cause the OR is scanned in the app itself.

Priority: W · Reason: using the phone camera to scan QR codes is too complex for this project.

### US11: Stay signed in

As a student who checks in several times a day, I want to stay signed in on my phone, so that I don't have to log in again every time I need to check in.(it doesmt log out multiples times a day, but its frequesnt enough thats its a probelm for everyone)

Priority: W · Evidence: interviews (the app constantly signs users out) · Reason: the brief doesn't require a login system, so the prototype has none.

### US12: Timetable without Wi-Fi

As a student without Wi-Fi on the way in, I want to see my timetable offline, so that I can still check where I'm going.

Priority: W · Evidence: interviews · Reason: offline support is too complex for this project.

## Parked ideas

These came up in the interviews but don't belong to either persona yet. Each could become a story with a third persona: school-specific events and workshops; reaching modules without going through Minerva; explaining that the timetable can sync with Google Calendar.