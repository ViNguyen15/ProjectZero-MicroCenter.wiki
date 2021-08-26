
What is a transaction?
- Time spent on the server from the time you get to the 
	server to the time that your code ends (end of file, end of trigger)

How can we track unauthorized org changes?
- The Setup Audit Trail ---- auditing the setup

How can we track unauthorized field changes?
- Field history tracking (20 fields, 18 months)
- Field Audit Trail (60fields, 10 years)

What are the different ways of deploying metadata?
- Unmanaged package
- Managed package
- SFDX CLI
- ant migration tool
- Change Sets (Only work between related Orgs)

What are the 4 sandbox types and their uses?
- Developer: Used for testing and development, and 
	used to be constantly up to date with a rapidly changing org (200MB data 200MB files, Refreshes once per day)
- Developer Pro: Used for testing and development, and used to be constantly 
	up to date with a rapidly changing org (1GB data 1GB files, Refreshes once per day)
- Partial Copy: User acceptance testing and training new users (5GB limit, refreshes once every 5 days)
- Full Copy: Final testing that needs the full data set (Exact replica of org, refreshes every 29 days)


