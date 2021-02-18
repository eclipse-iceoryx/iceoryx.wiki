# Eclipse iceoryx developer meetup
**Date:**  2021/02/18

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees
* Michael Pöhnl, Apex
* Christian Eltzschig, Apex
* Dietrich Krönke, Apex
* Martin Hintz, Bosch
* Mathias Kraus, Apex
* Marika Lehmann, Apex
* Jeff Ithier, Apex 
* Simon Hoinkis, Apex
* Matthias Killat, Apex



## Agenda
1. General: Are there other agenda points?, 2 mins
1. [tiny-json Eclipse CQ](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=23041), 5 min, Pöhnl
1. Update 1.0 release, 10 min, Pöhnl
1. Refactoring of roudi_process/process_manager (short sync), 5 min, Hintz
1. Bug or feature: duplicated entries (same service, instance, event) in gateway config file?, 5 min, Hintz
1. Introspection output. How to deal with multi page output over SSH?, 5 min, Hintz

## Minutes
### Agenda point 3
- Planned release date is April 1th, 2021
- Code freeze March 18th, 2021
### Agenda point 4
- Refactoring of roudi_process/process_manager currently no topic
- Other topics
  - Direct introspection logging in file without the existing client (also memory optimization, and better format for parsing), also agenda point 6
  - Code refactoring according to CONTRIBUTING.md [naming convention](https://github.com/eclipse-iceoryx/iceoryx/blob/master/CONTRIBUTING.md#naming-conventions). All files that have f_*
  - Doxygen refactoring  
### Agenda point 5 
- This is a bug and not a feature