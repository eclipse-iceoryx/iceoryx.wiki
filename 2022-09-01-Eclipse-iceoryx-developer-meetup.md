# Eclipse iceoryx developer meetup

**Date:**  2022/09/01

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees 

* Simon Hoinkis, Apex.AI GmbH
* Dietrich Krönke, Apex.AI GmbH
* Marika Lehmann, Apex.AI GmbH
* Matthias Killat, Apex.AI GmbH
* Alio Safar, University graduate


## Agenda
1. General: Introduction of new participants, 10 mins
1. General: Are there other agenda points?, 2 mins
1. Discussion about AUTOSAR rules
   1. `A12.8.7`
   1. `A15.4.2`
   1. `A8.2.1`
1. Release plan for `v3.x`
1. Monitoring disabled by default

## Minutes

3. Might be disabled globally
4. `v3.0` does not have fixed date (somewhere in 2023)
   1. New features
      1. Lots of quality improvement in iceoryx_hoofs (Axivion Static code analysis with AUTOSAR ruleset, cleaned up repository, etc.)
      1. Logger and error handler refactoring
      1. Bazel build support
      1. Besides that no major other new features
5. Matthias pointed out that we could get resource issues when lots of process die and the the resources in shared memory are not cleaned up, but leak. Monitoring thread in RouDi could check for the FileLocks created by the PoshRuntime.

