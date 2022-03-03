# Eclipse iceoryx developer meetup
**Date:**  2022/03/03

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees

* Simon Hoinkis, Apex.AI
* Mathias "Bob" Kraus, Apex.AI
* Vamsi Krishna, Lear Corp.

## Agenda
1. General: Introduction of new participants, 10 mins
2. General: Are there other agenda points?, 2 mins
3. Read modify write pipeline [#927](https://github.com/eclipse-iceoryx/iceoryx/issues/927), Vamsi, 10 min
4. Merge window for `v2.0` closing 2022/03/04 18:00 CET, Hoinkis, 5 mins
5. Release name for `v2.0`, Hoinkis, 5 mins
6. C Binding troubles [#1218](https://github.com/eclipse-iceoryx/iceoryx/pull/1220), Bob, 5 mins

## Minutes

3. #927 won't be implemented for `v2.0`. It is a topic for `v3.0`. Vamsi needs to discuss contribution of this feature with VPs.

4. Just an FYI, no further info.

5. Please [vote](https://nuudel.digitalcourage.de/KHMZu2N1RxQQJTOD)!

6. Related to stack usage, C header missing the sizes of C++ objects, currently are magic numbers which are different on the various platforms and architectures iceoryx supports. Quick solution for `v2.0` **use the heap** This keeps ABI compatibility. 
