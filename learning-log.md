## Week 1 (Dec 7 - Dec 12)

**What I learned:**
IAM is the cybersecurity discipline for creating and protecting digital identities and user access permissions. Its goal: the right people get the right resources for the right reasons at the right time.

**What confused me:**
nothing so far

**What I built:**
A glossary of 10 IAM terms (!glossary.md) and this repo.

**What I want to learn next:**
Build the Entra tenant

**Hours spent:**
10+ hours

## Week 2 (Dec 14 - Dec 19)
**What I learned:**
I learned how to create users, groups and departments in Microsoft Entra ID. I also learned how to add screenshots to a GitHub log, including how to write spaces in file names as %20 so the links work.

**What confused me:**
At first my screenshots didn't show on GitHub. The cause was spaces in the file names, and the fix was writing them as %20.

**What I built:**
I built a Microsoft Entra ID lab tenant with 10 test users across four departments: Sales (3), Finance (3), IT (2) and HR (2). Each department has a security group with its matching members, and an All Employees group holds everyone. Membership is assigned manually, which sets up the Mover and Leaver tests in later weeks. I also created an emergency admin account to exclude from Conditional Access policies.

![All Employees](week-2/ALL%20Employees%20(2).png)

![Finance Group](week-2/Finance%20Group%20(1).png)

![Groups and members](week-2/Groups%20(1).png)

![HR Group](week-2/HR%20Group%20(1).png)

![IT Group](week-2/IT%20Group%20(1).png)

![Sales Group](week-2/Sales%20Group%20(1).png)

**What I want to learn next:**
MFA and Conditional Access

**Hours spent:**
10+ hours

## Week 3 log entry: Conditional Access

**What I learned:** I built three Conditional Access policies in report-only mode: require MFA for all users except the emergency account, require MFA for admins, and block sign-ins from outside my country using a named location. I signed in as two test users, then opened the sign-in logs and used the Report only tab to see which policy applied. Report-only mode shows what a policy would do without locking anyone out, so I would test a block policy this way before turning it on in a real company.

**What I built:**
- **CA01 - Require MFA all users:** Result was *Report-only: User action required*. The test user (Blue Sales) would have been prompted for MFA, so a stolen password alone would not be enough to get in.
- **CA02 - Require MFA admins:** Did not apply, because that test user is not an admin.
- **CA03 - Block outside allowed country:** Did not apply, because the sign-in came from the allowed country.



![Report-only results for CA01](week-2/CA01-report-only%20(2).png)

**What confused me:** 
Signing in and out of different accounts, and waiting for the system to update before I could build all three policies.

**What I want to learn next:** 
The SC-300 study guide, starting with the authentication and access management domain.

**Hours spent:** 6+
