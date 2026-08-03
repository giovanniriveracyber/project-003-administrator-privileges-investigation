\# Project 003 – Administrator Privileges Investigation

\---

\#\# Project Information

\*\*Project:\*\* Project 003

\*\*Title:\*\* Administrator Privileges Investigation

\*\*Investigator:\*\* Giovanni Rivera

\*\*Environment:\*\* Windows 11 Home

\*\*Status:\*\* Completed

\*\*Project Type:\*\* Guided Windows Security Investigation

\---

\# Executive Summary

This project investigated administrator privileges on a Windows 11 workstation.

The objective was to determine whether the current account belonged to the local Administrators group and understand why administrator privileges are important during cybersecurity investigations.

Evidence was collected using built-in Windows Command Prompt utilities.

No suspicious privilege assignments were identified during this investigation.

\---

\# Investigation Objectives

The investigation aimed to answer the following questions:

\- Does the current account belong to the Administrators group?  
\- Which accounts are members of the local Administrators group?  
\- Why are administrator privileges important?  
\- Why should administrator privileges always be verified instead of assumed?

\---

\# Tools Used

\- Windows Command Prompt  
\- Windows 11 Home  
\- Snipping Tool

\---

\# Commands Used

\`\`\`cmd  
whoami /groups

net localgroup Administrators  
\`\`\`

\---

\# Evidence Summary

Evidence collected during this investigation included:

\- Current user group memberships  
\- Local Administrators group membership  
\- Supporting screenshots documenting command output

\---

\# Findings

\#\# Finding 1

The current account belongs to multiple Windows security groups.

\---

\#\# Finding 2

The current account was identified as a member of the local Administrators group.

\---

\#\# Finding 3

The local Administrators group contains accounts with elevated privileges capable of performing system-level administrative tasks.

\---

\#\# Finding 4

Administrator privileges should always be verified using evidence rather than assumed.

\---

\# Lessons Learned

This investigation reinforced several important concepts:

\- Windows uses security groups to assign permissions.  
\- Administrator privileges provide elevated access.  
\- Multiple commands answer different investigative questions.  
\- Good investigations rely on collected evidence rather than assumptions.

\---

\# Final Conclusion

This investigation successfully confirmed that the current Windows account belonged to the local Administrators group.

The project demonstrated how Windows security groups can be investigated using built-in tools while reinforcing the importance of evidence-based analysis.

\---

\# Disclaimer

This investigation was completed as part of a structured cybersecurity learning project.

All commands were executed personally, and all observations and documentation were created from the investigation performed in a personal Windows lab environment.  
