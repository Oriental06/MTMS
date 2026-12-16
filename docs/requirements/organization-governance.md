\# Organization Governance and Administration



\## 1. Purpose



This document defines the organization creation process, membership rules, leadership structure, administrative permissions, and founder succession rules for the Motorbike Tour Management System (MTMS).



These rules apply to every organization managed within MTMS.



\## 2. Organization Creation



1\. End users cannot directly create organizations, clubs, or groups.

2\. Prospective founders must submit an organization creation application and the required documentation.

3\. Only System Administrators can review applications and create organizations.

4\. After creating an organization, the System Administrator manually assigns its Founder.

5\. The assigned Founder automatically becomes the organization's first Administrator.



\## 3. Organization Leadership Structure



Each organization has the following roles:



| Role | Maximum | Description |

|---|---:|---|

| Founder | 1 | Original, permanent identity assigned during organization creation. |

| F-Administrator | 1 | Designated leadership successor with elevated administrative privileges. |

| Administrator | Multiple | Organization administrator with standard administrative privileges. |

| Member | Multiple | Ordinary organization member. |



\### 3.1 Founder



\- Exactly one Founder is assigned when an organization is created.

\- The Founder identity is permanent and cannot be transferred to another member.

\- The Founder automatically becomes the first Administrator.

\- The Founder can promote ordinary members to Administrator.

\- The Founder can revoke the Administrator privileges of other Administrators.

\- The Founder can appoint or replace the F-Administrator.

\- The Founder can voluntarily leave the organization or demote themselves to an ordinary member, subject to the succession requirements in Section 6.



\### 3.2 F-Administrator (First Administrator)



\- An organization can have at most one active F-Administrator at any given time.

\- The F-Administrator must be an existing organization member.

\- The F-Administrator has elevated administrative privileges, second only to the active Founder.

\- The F-Administrator can promote ordinary members to Administrator.

\- The F-Administrator can revoke the Administrator privileges of other Administrators.

\- The F-Administrator can appoint or replace the F-Administrator, including appointing a successor before leaving or demoting themselves.

\- The F-Administrator does not inherit the Founder identity or Founder badge.



\### 3.3 Administrator



\- Administrators can manage organization operations according to their assigned permissions.

\- Administrators can view, approve, or reject membership requests.

\- Administrators cannot promote members to Administrator.

\- Administrators cannot revoke another Administrator's privileges.

\- Administrators cannot appoint or replace the F-Administrator.



\### 3.4 Member



\- Members can participate in organization activities.

\- Members do not have administrative privileges unless promoted or granted specific permissions.



\## 4. Administrative Permission Matrix



| Permission | Founder | F-Administrator | Administrator |

|---|:---:|:---:|:---:|

| Promote members to Administrator | Yes | Yes | No |

| Revoke other Administrators | Yes | Yes | No |

| Appoint or replace F-Administrator | Yes | Yes | No |

| View membership requests | Yes | Yes | Yes |

| Approve membership requests | Yes | Yes | Yes |

| Reject membership requests | Yes | Yes | Yes |

| Manage organization settings | Yes | Yes | According to permissions |



The Founder and F-Administrator have elevated administrative authority. Regular Administrators cannot perform actions reserved for these two roles.



\## 5. Organization Membership



Registered users can become organization members through the following methods:



1\. \*\*Public organization directory:\*\* Users can discover public organizations and submit membership requests.

2\. \*\*Member referral links:\*\* Users can use referral links shared by existing organization members to request membership.

3\. \*\*Direct invitations:\*\* Users can receive and accept invitations from organization Administrators.



Membership requests can be viewed, approved, or rejected by any Administrator belonging to the relevant organization.



Regular members cannot approve or reject membership requests.



\## 6. Founder and F-Administrator Succession



\### 6.1 Founder Leaving or Demoting



The Founder has two options:



\*\*Option A: Leave the organization\*\*

\- The Founder's organization membership ends.

\- The Founder becomes a normal platform user.

\- The Founder can discover and join other organizations.

\- The original Founder identity and badge remain recorded in the original organization.



\*\*Option B: Demote themselves\*\*

\- The Founder voluntarily gives up their Administrator privileges.

\- The Founder remains an ordinary member of the organization.

\- The Founder badge remains unchanged.

\- The Founder no longer has administrative permissions.



Before either action, an F-Administrator must already be designated.



If no F-Administrator exists, the Founder must appoint one before leaving or demoting themselves.



\### 6.2 F-Administrator Leaving or Demoting



Before leaving the organization or demoting themselves to an ordinary member, the F-Administrator must appoint another eligible organization member as the replacement F-Administrator.



This ensures that the organization retains an active F-Administrator.



\### 6.3 Replacing an F-Administrator



\- The Founder can appoint or replace the F-Administrator.

\- The current F-Administrator can appoint a successor.

\- When a replacement is appointed, the previous F-Administrator loses the F-Administrator designation.

\- The newly appointed member receives the F-Administrator privileges.

\- Only one active F-Administrator can exist at a time.



\### 6.4 Founder Identity Preservation



The Founder identity is permanent and non-transferable.



Even after the original Founder leaves or demotes themselves:

\- The original Founder remains recorded as the organization's Founder.

\- The Founder badge remains associated with their identity.

\- The F-Administrator does not become the new Founder.

\- The organization does not receive a replacement Founder.



\## 7. Founder Badge



The organization profile must display the original Founder's identity through a dedicated Founder badge.



The badge represents historical identity, not current administrative authority.



The badge remains visible even if the Founder:

\- Demotes themselves to an ordinary member.

\- Leaves the organization.



The Founder badge must not imply that its holder currently has administrative permissions.



\## 8. Platform-Level Administration



System Administrators operate at the platform level, while organization Administrators operate within their respective organizations.



System Administrators are responsible for:

\- Reviewing organization creation applications.

\- Verifying required documentation.

\- Creating organizations.

\- Assigning the initial Founder.



Organization Administrators are responsible for routine organization management within their own organizations.



\## 9. Security and Authorization Principles



1\. Organization administrative permissions must be scoped to the relevant organization.

2\. Users must not gain administrative permissions in an organization merely because they hold an administrative role in another organization.

3\. Only authorized roles can perform leadership and administrative actions.

4\. Membership changes and administrative role changes should be recorded for accountability.

5\. The system must enforce the maximum of one Founder identity and at most one active F-Administrator per organization.

6\. Founder identity must be stored separately from current membership and administrative permissions.



\## 10. Decisions Not Yet Finalized



The following topics require separate decisions before implementation:



\- What happens if the Founder and F-Administrator both become unavailable?

\- What happens if the F-Administrator leaves without appointing a successor?

\- Can the Founder or F-Administrator be removed or suspended by a System Administrator?

\- What happens if an organization has no active F-Administrator?

\- What exact permissions can regular Administrators receive?

\- Can ordinary members invite other users, and under what conditions?

\- What happens to an organization's tours and resources when a member leaves?



These questions are intentionally left open rather than assuming behavior that has not yet been agreed upon.

