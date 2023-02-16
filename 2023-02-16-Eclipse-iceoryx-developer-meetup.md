# Eclipse iceoryx developer meetup

**Date:**  2023/02/16

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees 

* Marika Lehmann, Apex.AI GmbH
* Christian Eltzschig, Apex.AI GmbH
* Mathias "Bob" Kraus, Apex.AI GmbH
* Simon Hoinkis, Apex.AI GmbH
* Dietrich Krönke, Apex.AI GmbH
* Michael Pöhnl, Apex.AI GmbH

## Agenda
1. General: Introduction of new participants, 10 mins
2. General: Are there other agenda points?, 2 mins
3. Are the copyright headers still needed?, Kraus
4. Proposal for extension of `ServiceDiscovery`, see [here](https://github.com/ros2/rmw_iceoryx/pull/84#issue-1521037155), Hoinkis
5. `noexcept` strategy for `v3.0` release, Kraus

## Minutes

3.  What happens if someone resigns from this copyrights and a new header is contributed? Check guidelines Eclipse foundation guidelines/handbook to simplify process
4. Needs more planning, nothing which will be done in short-term. Still a few open issues about both introspection and `ServiceDiscovery`, needs consolidation. A rough idea is to have a more generic framework API an not so much ara::com-esque, so that users have a stable API (library) and do not subscribe to introspection topics anymore and rely on implicit data structures.
5. Keep `noexcept` for `v3.0` release, after release (as part of iox#1032?) adapt strategy e.g. derive iexception safety from stored type `T` in template context


