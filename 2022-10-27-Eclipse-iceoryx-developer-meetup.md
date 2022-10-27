# Eclipse iceoryx developer meetup

**Date:**  2022/10/27

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees 

* Simon Hoinkis, Apex.AI GmbH
* Mathias "Bob" Kraus, Apex.AI GmbH
* Marika Lehmann, Apex.AI GmbH
* Dietrich Krönke, Apex.AI GmbH
* M. Fatih Cint (Autoware Foundation)

## Agenda
1. General: Introduction of new participants, 10 mins
1. General: Are there other agenda points?, 2 mins
1. `iceoryx_hoofs` Coding rules: `CamelCase` or `snake_case`
1. Segfault when a subscriber dies #1740
1. iceoryx experience

## Minutes

1. `snake_case` feels more natural to many developers, it's not a major decision but at some point we have to come to a decision :)
1. Not clear yet if this is a bug, so far not reproducible in an iceoryx-only environment, Bob will also have a look
1. Fatih did use iceoryx in galactic, but had a problem when initializing the message using cyclone, if this a blocker create a bug report
