Planned process automation

> Validation Rules

> > (Ready for test) Flagged contacts can't create new posts

> > (Ready for test) Emails from banned contacts can't be used again for new contacts (Mediated by flow 2)

> Approval Processes

> > (not yet implemented) Mod Manager approves cases for banning contacts

> > (Ready for test) Ad Manager approves new ads (Currently allows choice of review but theoretically should go to the Ad Manager)

> Workflows

> > (Ready for test) Create review task for moderator when a post is flagged

> > (Ready for test) Email contact when they receive friend request

> Process Builder

> > (Bugged) Increments flagged post count for contact after every flag (currently probably fires again when post is removed)

> > (Ready for test) Flags contact and creates case against user after a set amount of flagged posts (Should be changed to fire when contact is updated)

> > (maybe) Log email of banned contacts, could be part of flow

> Flows

> > (Not yet implemented) Guide moderators through banning contacts (reset flagged count if not banned)

> > (Ready for test) Checks if email field for new contact is associated with a previously banned contact and triggers validation rule 2

> > (maybe) Remove all of a banned contact's remaining posts

-todo

> Fix try catch on banning contacts

> Fix internal duplicate check in createMirrors (maybe not, already at least O(n^2))

> More specific exceptions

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
