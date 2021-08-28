Examples of Required Concepts

Part 1

Data Model
> Appendix A

Security
> **Org level:** Only CEO can login outside business hours.

> **Object level:** Roles and object level permissions in Appendix B.

> **Record level:** Moderators are given delete access to posts that have 'flagged for review' checkbox checked.

> **Field level:** Moderators have no read access to personal data, Mod Manager has read access for email only, used to ban that email from creating more accounts.

> **Hierarchy:** Cases can only be written by Moderator who creates the case and Mod manager. I don't believe cases are normally created by the user handling them but I'm using it as a chance to demonstrate hierarchical access.

> **Permission sets:** Mod Manager has delete access for contacts through permission set.

> Note: Deletion privileges for moderators are currently non-functional, edit access is available in it's place. As sharing rules are unable to extend delete access we will need a trigger to transfer ownership of flagged posts or banned users to the assigned moderator or queue.

UI
> **List views:**

> -Ads has two list views, one for Video ads and one for Graphic Ads.

> -Posts has separate view for Flagged Posts

> -Groups has two list views, one for large groups (3+ members), and one for small groups (2 or fewer)

> **Page Layouts:** Created by and Last modified by removed on all tabs, auto numbers hidden on all junction objects.

> **Record types:** Ads have two available types; Graphic and Video. Video Format is restricted to Not Applicable for Graphic Ads.

> **Dynamic Forms:** Ad Record page updated to Lightning. Length and Video Format not visible on Ads with Video Format set to Not Applicable.

Part 2

Triggers

> **Prevent Duplicates:** Displays an error whenever a duplicate junction object would be created (with the exception of Ad Feed)

> **Transfer Flagged:** Transfers ownership of any flagged post to the Moderator Queue and any banned Contact to the Mod Manager

> **Create/Delete Mirrors:** Creates an identical but reversed copy of any accepted Friend Request, and deletes both entries if either is ever deleted

> (Context: Friends List is a junction object between two contacts, but a junction can't have two master detail relationships to the same object. This method must be implemented to ensure proper deletion of junctions when either contact is deleted.)

Part 3

Process automation

> **Validation Rules**

> > Banned contacts can't create new posts

> > Ad feeds can't be created until it's ad has been approved

> **Approval Processes** (Approvers are currently set to alternate users due to active user restrictions) 

> > Mod Manager approves Banned Email object for banning contacts

> > Ad Manager approves new ads

> **Workflows**

> > Create review task for moderator when a post is flagged

> > Email contact when they receive friend request

> **Process Builder**

> > Increments flagged post count for contact after every flag

> > Flags contact and submits Banned Email object for approval after a set amount of flagged posts

> **Flows**

> >  Bans a new contact if its email field is associated with a previously banned contact

> >  Bans a contact whenever a new Banned Email object is created for the contact's email


Appendix A (Objects)
> Account: defaults

> Contact: Banned(checkbox)

> Case: lookup(Post)

> Group: Group Name(text), Date Created(date), Main Page(url), Total Members(rollup)

> Post: Name(auto number), Contact, Time Created(date/time), Edited(checkbox), Flagged(checkbox), Total Likes(rollup)

> Ad: Name(text), Account, Record Types(Graphic/Video), video format(picklist), cost per ad(currency), total views(rollup), total revenue generated(formula)

> Group Member: Name(auto number), lookup(Contact), lookup(Group)

> Like List: Name(auto number), lookup(Contact), lookup(Post)

> Ad Feed: name(auto number), lookup(Contact), lookup(Ad)

> Friends List: Name(auto number), lookup(Contact) (Master Detail), lookup(Contact) (Lookup), Request accepted(checkbox)

Appendix B (Roles and Permissions)

> CEO: crud everything (through view/edit all data)

> Moderator: rd posts (only delete flagged posts), r contacts (personal info hidden)

> Mod Manager (permission set): Moderator plus d contacts, r contact.email to ban reuse

> Market Research Manager: r everything (personal info hidden)

> Ad Manager: crud Accounts, crud ads, r contacts (personal info hidden)