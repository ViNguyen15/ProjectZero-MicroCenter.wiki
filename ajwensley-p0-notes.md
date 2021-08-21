-todo

> Complete testing methods (For every trigger all (trigger events and methods (TP, TN, TS, TB, TRU)))

> > createMirrors, deleteMirrors (separate classes?)

> > transferFlaggedPost, transferFlaggedContact

> > checkDuplicates for Friends List, Group Member, and Like List

> Fix try catch on banning contacts

> Update functionality of checkDuplicates to include records to be input, maybe separate records for separate input

> Fix interaction between checkDuplicates and creteMirrors

> More specific exception for TRU test for createMirrors

> Fix names of classes


-problems

> Ad cost field can contain partial cents

> Groups name overlaps with preexisting tab

> Could change lookup relationships in Ad and Post to master-detail relationships

> Junction prevention trigger doesn't work on updating friends list



-notes

> Ad Assignment Comittee created as public group between Ad Manager and Market Research Manager, no functionality yet.

> Trigger for transferring ownership of banned contacts to Mod Manager for deletion implemented, only works when Mod Manager is an active User


-future

> part 1: data model, role hierarchy and ui

> part 2: triggers, testing, github

> part 3: process automation, workflows, process builder, approval processes, flows, validation rules
