-todo

> More specific exception for TRU test for createMirrors

> Complete testing methods (TP, TN, TS, TB, TRU for all trigger events and methods)

> > createMirrors, deleteMirrors

> > transferFlaggedPost, transferFlaggedContact

> > checkDuplicates for Friends List, Group Member, and Like List

> Fix try catch on banning contacts

> Fix names of classes


-problems

> Ad cost field can contain partial cents

> Groups name overlaps with preexisting tab

> Should make certain junction combinations unique

> Could change lookup relationships in Ad and Post to master-detail relationships

> Add total friends field in contact (see friends list situation below)

> Junction prevention trigger doesn't work on updating friends list



-notes

> Nothing interesting currently happening with groups or friends lists, or the Market Research Manager position.

> Didn't add extra fields to standard obects, besides adding lookup to post on case.

> Ad Assignment Comittee created as public group between Ad Manager and Market Research Manager, no functionality yet.

> Flagged Post Queue created as a queue for moderator team, no functionality yet. Trigger implemented to transfer ownership of flagged posts to queue.

> Added cases for posts flagged for review.

> Added record types for ad, graphic or video.

> Added filtered lists for ad type.

> Added charts for revenue, both by ad and by company.

> Trigger for transferring ownership of banned contacts to Mod Manager for deletion implemented, only works when Mod Manager is an active User



> > Friends list has lookup relationship and master detail with contacts.

> > Could create rollup field for number of friends for each contact but can't rollup the lookup side, would have to double the records and flip them, that would give me each value on the master detail side once.

> > Any contacts on the lookup side of friends list will not remove the friends list entry if deleted, if doubled as above would remove one copy of each.

> > Friends list also has checkbox field, not sure if it still counts as junction object (probably does).

> > Could make separate sections in related tab for pending friend requests and accepted ones.


-future

> part 1: data model, role hierarchy and ui

> part 2: triggers, testing, github

> part 3: process automation, workflows, process builder, approval processes, flows, validation rules
