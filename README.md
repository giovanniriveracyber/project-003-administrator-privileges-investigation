\# Project 003 – Administrator Privileges Investigation

\> Documenting my cybersecurity journey one project at a time.

\---

\#\# Overview

This project focused on investigating Windows administrator privileges using built-in Command Prompt tools.

Rather than memorizing commands, the goal was to answer investigative questions using evidence collected directly from the system.

\---

\#\# Skills Demonstrated

\- Windows Security Fundamentals  
\- Windows User Groups  
\- Administrator Privileges  
\- Command Prompt  
\- Evidence Collection  
\- Technical Documentation  
\- Analytical Thinking

\---

\#\# Investigation Questions

\- Does my account belong to the Administrators group?  
\- Which accounts are members of the local Administrators group?  
\- Why are administrator privileges important?  
\- Why should investigators verify permissions instead of making assumptions?

\---

\#\# Commands Used

\`\`\`cmd  
whoami /groups

net localgroup Administrators  
\`\`\`

\---

\#\# Key Findings

\- Windows assigns permissions through security groups.  
\- The current account belonged to the local Administrators group.  
\- Administrator privileges should always be verified using evidence.  
\- Different commands answer different investigative questions.

\---

\#\# Screenshots

| Figure | Description |  
|---------|-------------|  
| Figure 1 | Current User Group Memberships |  
| Figure 2 | Local Administrators Group |

\---

\#\# Biggest Lesson

\> Administrator privileges should always be verified with evidence, not assumed.

\---

\#\# Repository Structure

\`\`\`text  
README.md

docs/  
    investigation-report.md

images/  
    figure-01-user-group-memberships.png  
    figure-02-local-administrators-group.png

resources/  
    commands-used.md  
\`\`\`

\---

\#\# About This Series

This repository is part of my public cybersecurity learning journey.

I'm documenting every investigation from beginner concepts to more advanced topics while building practical investigation, documentation, and analytical skills.

Current Progress

\- ✅ Project 001 – Windows Event Investigation  
\- ✅ Project 002 – Windows Accounts Investigation  
\- ✅ Project 003 – Administrator Privileges Investigation

\---

\#\# Next Project

\*\*Project 004 – Windows Running Processes Investigation\*\*

\---

\#\# Disclaimer

This project documents a guided educational investigation completed in a personal Windows lab environment.

All commands were personally executed, and all documentation reflects my own observations and learning.

