Planned process automation

> Validation Rules

> > (Finished) Flagged contacts can't create new posts

> > (Removed) Emails from banned contacts can't be used again for new contacts (Mediated by flow 2)

> > (Finished) Ad feeds can't be created until it's ad has been approved

> Approval Processes

> > (Finished) Mod Manager approves Banned Email object for banning contacts (currently reviewed by moderator, in theory should be mod manager)

> > (Finished) Ad Manager approves new ads (Currently allows choice of review but theoretically should go to the Ad Manager)

> Workflows

> > (Finished) Create review task for moderator when a post is flagged

> > (Finished) Email contact when they receive friend request

> Process Builder

> > (Finished) Increments flagged post count for contact after every flag

> > (Finished) Flags contact and submits Banned Email object for approval after a set amount of flagged posts (could be changed to fire when contact is updated)

> Flows

> > (Scrapped) Guide moderators through banning contacts (reset flagged count if not banned) (get back to this one)

> > (Finished) Checks if email field for new contact is associated with a previously banned contact and triggers validation rule 2

> > (Finished with problem) Set's banned field on contact to true whenever a new Banned Email object is created for it's email (Currently conflicts with validation rule 2)

> > (Scrapped) Remove all of a banned contact's remaining posts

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
