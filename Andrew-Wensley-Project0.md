Examples of Required Concepts

Data Model
> Appendix A

Security
> **Org level:** Only CEO can login outside business hours.

> **Object level:** Roles and object level permissions in Appendix B.

> **Record level:** Moderators are given delete access to posts that have 'flagged for review' checkbox checked.

> **Field level:** Moderators have no read access to personal data, Mod Manager has read access for email only, used to ban that email from creating more accounts.

> **Hierarchy:** Cases can only be written by Moderator who creates the case and Mod manager. I don't believe cases are normally created by the user handling them but I'm using it as a chance to demonstrate hierarchical access.

> **Permission sets:** Mod Manager has delete access for contacts through permission set.

> Note: Deletion privileges for moderators are currently non-functional, edit access is available in it's place. As sharing rules are unable to extend delete access we will need a trigger to transfer ownership of flagged posts to the assigned moderator or queue. Deletion of banned contacts by Mod Manager is held up by field level access for personal data, will have to either extend visibility of personal data to the Mod Manager or transfer contact deletion responsibilities to another employee.

UI
> **List views:**

> -Ads has two list views, one for Video ads and one for Graphic Ads.

> -Posts has separate view for Flagged Posts

> -Groups has two list views, one for large groups (3+ members), and one for small groups (2 or fewer)

> **Page Layouts:** Created by and Last modified by removed on all tabs, auto numbers hidden on all junction objects.

> **Record types:** Ads have two available types; Graphic and Video. Video Format is restricted to Not Applicable for Graphic Ads.

> **Dynamic Forms:** Ad Record page updated to Lightning. Length and Video Format not visible on Ads with Video Format set to Not Applicable.

Appendix A (Objects)
> Account: defaults

> Contact: defaults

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