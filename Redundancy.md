# Outages with Redundancy
Redundancy may bring bigger challenges that expected.
The challenge is that redundancy means there can be outages of a CI
that aren't persisted in an Outage model.
Specific challenges:

* Events, and therefore Notifications, are associated with Outages
* We need to show in the grid and calendar views
that a service is unavailable, even if there is no Outage

There may be others.

# Possible Solutions
* Create and delete Outages on all changes to an Outage
* Have a VirtualOutage model (ugh, preferably with a better name) that can be generated on the fly

## Create and Delete Outages
Some arguments in favour:

* Changes to Outages should be less frequent than queries
* Leaves most of the code unchanged
* Might be extensible to solve other potential performance issues

Some against:

* Some complexity is knowing what the system can automatically delete
* Should someone be able to watch a system-generated Outage?
* Possibly other issues -- have to analyze a bit
* The code in SaveOutages is already pretty complex (is it time to change?)

### Implementation
Could be implemented as a sub-class of Outage.

## Virtual Outages
Some arguments in favour:

* Maintains the semantic of Outage as some work that someone is doing
* Don't have to do anything on save or delete of Outage

Some against:

* Code executed every time someone queries

### Implementation
Could be implemented as an ActiveModel that mimics Outage.
