# Eclipse iceoryx developer meetup
**Date:**  2021/02/04

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees
* Michael Pöhnl, Apex
* Julian Müller, Bosch
* Andy Riexinger, Bosch
* Christian Eltzschig, Apex
* Carolina Garcia-Banos Garzon, Bosch
* Marika Lehmann, Apex
* Shankar, Bosch
* Simon Hoinkis, Apex
* Martin Hintz, Bosch
* Matthias Killat, Apex
* Mathias Kraus, Apex

## Agenda
1. General: Are there other agenda points?, 2 mins
1. Update on license headers, Krönke, 15 mins
1. Unit Testing best practices, Kraus, 10 mins
1. Update iceoryx_1.0.0 [project](https://github.com/eclipse-iceoryx/iceoryx/projects/2), Poehnl, 10mins  
1. Fuzzing Wrappers for Iceoryx, Mueller/Hintz, 5 mins
1. Use of tools/libs with different license (e.g. MIT) in iceoryx, Hintz, 5 mins

## Minutes
### Agenda point 2
- There will be a pull request with updated CONTRIBUTIONS.md
### Agenda point 3
- There will be a pull request with best-practice-for-testing.md
### Agenda point 5
- Julian Mueller will provide Fuzzing Wrappers based on AFL (American Fuzzy Lop)
### Agenda point 6
- JSON as alternative to TOML config files 
- Using [tiny JSON](https://github.com/rafagafe/tiny-json/blob/master/tiny-json.c) 
- MIT license should be fine (TOML dependency is also MIT)
- Michael Pöhnl to create a ticket for Eclipse clarification (Input from Martin Hintz)
  - https://dev.eclipse.org/ipzilla/show_bug.cgi?id=23041