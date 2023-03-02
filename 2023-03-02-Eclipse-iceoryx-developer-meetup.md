# Eclipse iceoryx developer meetup

**Date:**  2023/03/02

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees 

* Mathias "Bob" Kraus, Apex.AI GmbH
* Simon Hoinkis, Apex.AI GmbH
* Marika Lehmann, Apex.AI GmbH
* Dietrich Krönke, Apex.AI GmbH
* Christian Eltzschig, Apex.AI GmbH
* Michael "MP" Pöhnl, Apex.AI GmbH

## Agenda
1. General: Introduction of new participants, 10 mins
2. General: Are there other agenda points?, 2 mins
3. Planning for `v3.0` release, Kraus/Hoinkis, 1h
   1. What has to be done?
      1. Setup voting for release name
      1. Eclipse paperwork (1h)
      1. Further cleanups in `iceoryx_dust` and `iceoryx_hoofs`
      1. Documentation validation
      1. Go through the `v3.0`, move issues to the next release and get an overview what still needs to be done
      1. Currently, roughly 80% of the classes in `iceoryx_hoofs` are `snake_case`, fix the `CamelCase` ones before the release to avoid future API breakage?
4. ECA signage check is not working

## Minutes

3. Discussion about whether a release is sensible or not as there and nearly no new features on `master` and only quality improvements. New users would be based on the latest code base like e.g. include paths.
   1. Decision is that there will be no `v3.0` release in the near future
4. ECA check is failing for https://github.com/eclipse-iceoryx/iceoryx/pull/1925 and it is not clear why, a support ticket should be opened with Eclipse if it continues to break

