\# Project 003 – Evidence Log

\---

\#\# Project Information

\*\*Project:\*\* Project 003

\*\*Title:\*\* Administrator Privileges Investigation

\*\*Investigator:\*\* Giovanni Rivera

\*\*Status:\*\* Completed

\---

\# Evidence Item 001

\#\# Evidence Name

Current User Group Memberships

\---

\#\#\# Screenshot

01-whoami-groups.png

\---

\#\#\# Command

\`\`\`cmd  
whoami /groups  
\`\`\`

\#\#\# Investigation Question

Which security groups is the current user a member of?

\#\#\# Observation

The command displayed multiple Windows security groups associated with the current account, including membership in the local Administrators group.

\#\#\# Why It Matters

Understanding group memberships helps investigators determine what permissions a user may have on the system.

\---

\# Evidence Item 002

\#\# Evidence Name

Local Administrators Group

\---

\#\#\# Screenshot

02-local-administrators-group.png

\---

\#\#\# Command

\`\`\`cmd  
net localgroup Administrators  
\`\`\`

\#\#\# Investigation Question

Which accounts belong to the local Administrators group?

\#\#\# Observation

The command listed the accounts that currently belong to the local Administrators group, including the built-in Administrator account and the current user account.

\#\#\# Why It Matters

Verifying administrator membership helps investigators confirm elevated privileges instead of assuming them.

\---

\# Evidence Summary

Two Windows commands were used during this investigation.

Each command answered a different investigative question.

When the evidence was combined, it confirmed that the current account belonged to the local Administrators group.

\---

\# Analyst Note

Good investigations are built on evidence.

Every conclusion in this project was supported by command output collected during the investigation.  
