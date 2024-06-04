# Fake Tag Database Commands

New Light has a distribution feature, managing balances for members. All commands except *balance* are restricted to authorized leadership.


## Command List
- `submitFakeTagger [sft,addfaketag,submitft] <hexcode> <actualClansTag> <shipName> {attachedScreenshot*}`; Submit a Fake Tagged ship to the FTDB.
- `scanFakeTagDB [sftdb,searchft] <key> <value>`; Searches the FTDB for all entries with a matching key-value. Valid Keys: submissionId,hexcode,shipName,actualClansTag,submissionDate,dateOfLastUpdate,submitterName,submitterId,owner,screenshot (URL of submitted screenshot, other keys are better & easier)
- `updateFakeTagSubmission [ufts] <submissionId> <key> <value>`; Updates information in a FTDB submission. Valid Keys: shipName,actualClansTag,owner,captains (See Below), screenshot (See Below)
- `deleteFakeTagSubmission [dfts] <submissionId> <reason>`; Deletes a FTDB submission, reason MUST be provided. (Restricted to Fake Tag DB Submissions Managers)
- `restoreFakeTagSubmission [rfts] <restorationDict>`; Restores a deleted submission using the restorationDict provided at deletion. CURRENTLY DISABLED. (Restricted to Fake Tag DB Submissions Managers)

_* == Optional, But Suggested_

### Description Of Keys & Argument Fields
- `hexcode` - Ship's Hexcode, without the "{}"
- `actualClansTag` - The tag/emoji of the clan that the ship actually belongs to, NO SPACES!!!
- `shipName` - Ship's Name, spaces allowed
- `attachedScreenshot` - A screenshot of the ship, uploaded as a message attachment; only the first attachment is used

#### Updating A Ship's Captains List
To update a ship's captains list, run `updateFakeTagSubmission <submissionId> captains <username>`. This will add the user to the list, running the command again with the exact same arguments removes the user from the list. 

#### Updating A Ship's Screenshot
To update a ship's screenshot, run `updateFakeTagSubmission <submissionId> screenshot screenshot`. The first attachment on the message is taken as the new screenshot.

### Fake Tag DB Submissions Managers
FTDBSMs are community members who are highly thought of and knowledgeable about many other users in the community. FTDBSMs are responsible for monitoring and fixing incorrect submissions and/or incorrect submission info updates. FTDBSMs have no clan requirements, no clan is excluded but members may be blacklisted from holding the position over power abuse concerns. 