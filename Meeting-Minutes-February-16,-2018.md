## Meeting 3
**Date**: February 16, 2018
<br>**Participants**: Colton Begert, Hugh Craig, Jordan Vogel, Frederic
Sauve-Hoover, Braedy Kuzma, Noel Corser, Mashrura Tasnim
<br>**Agenda**:
* Meet with Dr. Corser
* Networking library
* Adding redux as a data store

**Outcome**:
* Dr. Corser reviewed the revisions to the user stories and approved them.
* Showed Dr. Corser our visual prototype, which he approved as well, with some
questions, amendments, and requested improvements.
  * Is changing roles during app operation going to cause issues?
    * No.
  * Cut respiratory rate, ENT/CO<sub>2</sub> slider from controller and monitor.
  * Systolic/diastolic can be merged. He will send us how they are correlated.
  * Compression timer. "Lap timer" for compressions during certain waveforms.
  Shouldn't be displayed anywhere, but should show up in a "stats screen" after
  the scenario is done.
  * Vital monitor is almost perfect.
    * ECG -> Heart rate.
    * Showing all waveforms should be selectable.
      * Disabling should be done by the controller, would like to be able to be
      disabled by the monitor (delighter).
      * Waveforms should entirely disappear but not affect the layout of the
      rest of waveforms.
  * Requested dynamic background and component movement, notified that it's a
  difficult task, unlikely to be done. Black background is fine for now.
* We asked for a list of vitals necessary to app operation.
  * Wave forms.
  * Conditions for wave form changes.
  * Dr. Corser agreed to send us an updated list.
* Compressions in progress.
  * change plood pressure and heart rate.
* Dr. Corser will send us initial face assets hopefully soon.


* We've decided on using Google's Nearby api to manage our network.
  * Uses bluetooth to pair and then wifi afterwards. It may fall back to
  bluetooth for message passing but we're unsure. More investigation required.
  * The redux architecture allows for manual implementation of bluetooth if
  necessary.


* Decided to implement our state representation in redux to allow us to
simultaneously update remote clients and ourself.