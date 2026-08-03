\# Commands Used

This document explains the purpose of each command used during Project 003\.

\---

\# Command

\`\`\`cmd  
whoami /groups  
\`\`\`

\#\# Purpose

Display the security groups associated with the current user account.

\---

\#\# Investigation Question

Which security groups does the current user belong to?

\---

\#\# Why This Matters

Group membership determines many of the permissions a user has within Windows.

Understanding these memberships helps investigators evaluate the privileges available to an account.

\---

\# Command

\`\`\`cmd  
net localgroup Administrators  
\`\`\`

\#\# Purpose

Display every account that belongs to the local Administrators group.

\---

\#\# Investigation Question

Which accounts currently have administrator privileges on this computer?

\---

\#\# Why This Matters

Administrator accounts have elevated permissions and are frequently targeted by attackers because they can perform sensitive system-level actions.

\---

\# Biggest Lesson

Don't memorize commands.

Learn the investigative question each command answers.

