Design Plans
==========

We have a number of plans for upcoming EIS environments.


Tighten up specifications
===========
EIS 0.5.1 already tightened up the requirements for the run state of the environment during creation of new entitites.  We want to tighten up further

 * Many environments can have delayed responses to requests (getPercepts, executeAction). The plan is to require that every result of an action becomes visible. See also the discussion in #3377
 * Thread safety of environments may be desirable. A number of environments do allow multi threading in principle but GOAL ensures single threaded run of environments because EIS does not require thread safety.


Fix ActException types
===
The "types" field in the ActException is to be replaced with a hierarchy of subclasses of ActException. #3440
