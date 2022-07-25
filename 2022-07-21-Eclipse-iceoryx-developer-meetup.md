# Eclipse iceoryx developer meetup

**Date:**  2022/07/21

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees 

* Marika Lehmann, Apex.AI GmbH
* Simon Hoinkis, Apex.AI GmbH
* Michael Pöhnl, Apex.AI GmbH
* Christian Eltzschig, Apex.AI GmbH
* Mathias Kraus, Apex.AI GmbH
* Dietrich Krönke, Apex.AI GmbH


## Agenda
1. General: Introduction of new participants, 10 mins
1. General: Are there other agenda points?, 2 mins
1. `U` suffix, 30 mins

## Minutes

3. `U` suffix for unsigned integers

| Ruleset    | `U` mandatory |
|------------|---------------|
|MisraC      | Yes           |
|MisraC++08  | No, just for hex/octal |
|AUTOSARC++14| No, just for hex/octal           |
|MisraC++2x  | ?           |
|CERTC++16   | No            |

Final decision: Remove `U` suffix and don't enforce it.
