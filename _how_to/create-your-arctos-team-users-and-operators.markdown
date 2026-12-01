---
title: Create Your Arctos Team
authors: Teresa J. Mayfield-Meyer, Shannen Robson, Michelle Koo, Erica Krimmel
date_updated: 2026-11-30
redirect_from:
  - /how_to/How-to-Create-your-Arctos-Team-Users-and-Operators.html
  - /how_to/How-to-Create-your-Arctos-Team-Users-and-Operators/
  - /how_to/how-to-create-your-arctos-team-users-and-operators.html
  - /how_to/how-to-create-your-arctos-team-users-and-operators/
---

This guide describes how to set up Arctos access for your team of staff, students, and/or volunteers who assist with data entry or other collection data management tasks.

Anyone can have an Arctos **user account**, which is needed to view and download data in Arctos. Users log into Arctos via a local account that they create on [https://arctos.database.museum](https://arctos.database.museum), or via an existing GitHub or Google account that Arctos uses to authenticate them. **Operators** are special users who are granted permissions to edit data and/or access data normally hidden from the public. Because some types of data (e.g. taxonomy, media, agents, places) are shared among collections, Operators who have access to these types of data must fully understand that Arctos is a shared system, and must always consider the implications of working in a shared system. When you are logged in as an Operator, you only have access to shared data and data from the collections to which you have permissions. This means that it makes sense for Operators to also have a separate Arctos user account to view data across all Arctos collections.

## Tasks for new users

If you are new to Arctos, or newly in a role where you will have access to edit data in Arctos, you need to become an Arctos Operator. To do so, follow these instructions:

1. **Create a TACC user account**. [Check if you already have one here](https://accounts.tacc.utexas.edu/login); if not, then create a new account at [https://accounts.tacc.utexas.edu/register](https://accounts.tacc.utexas.edu/register). Note that your affiliation and email address should be those associated with an Arctos institutional member (not a Gmail or other personal email).
1. **Log into Arctos using the "Log in with TACC" button** and credentials for your newly created account. This creates a new Arctos account with your TACC credentials.
1. **Add your preferred email to your Arctos profile**. Arctos sends notifications to Operators via email so it is important that you add an email account that you check regularly to Arctos. Go to your Arctos account profile (click _Profile_ in the top right menu) and add your preferred email address; it does NOT need to be the same as your TACC account email.
1. **Create a GitHub account** if you expect to do more than basic data entry and don’t already have one. See [How To Create A GitHub Account]({% link _how_to/use-github-for-arctos.markdown %}). If you already have a GitHub account, just use the one you have!
1. **Tell your Arctos manager your TACC and GitHub usernames**. Your Arctos manager is the person authorized to grant Operator permissions for the collection you work with. Depending on the circumstance, this may be your supervisor, a colleague, or an Arctos staff member. If you are unsure whether you need a GitHub account, start by telling your Arctos manager your TACC username; your GitHub account can always be linked later.

### TACC tips

Following TACC's security policies keeps Arctos database operations safe! See TACC [account documentation](https://docs.tacc.utexas.edu/basics/accounts/) for troubleshooting common problems. In particular, see TACC's [limitations on email addresses](https://docs.tacc.utexas.edu/basics/accounts/#newaccounts). Before requesting additional help, ensure that you can [log in to your TACC account](https://accounts.tacc.utexas.edu/login?redirect_url=profile), and that multi-factor authentication is enabled for your account.

Other helpful links include:
 - [Reset Password](https://accounts.tacc.utexas.edu/forgot_password)
 - [Find your username](https://accounts.tacc.utexas.edu/forgot_username)
 - [TACC login support](https://accounts.tacc.utexas.edu/login_support)

## Tasks for Arctos managers

In this context, Arctos managers are people authorized to grant Operator permissions for one or more Arctos collections, e.g. a Collection Manager or Curator at an Arctos member institution. These people have the `manage_collection` role assigned to their Operator account, and should be listed as one of the contacts on the Arctos collection. It is important to have someone from the member institution actively managing access to Arctos collection(s), because Arctos staff can't always tell who should or should not be given permissions. The following sections describe common tasks for Arctos managers.

If you have someone new to Arctos, or newly in a role where they need access to edit data in Arctos, you need to make them an Arctos Operator. First, have the new person follow the instructions above in [Tasks for new users](#tasks-for-new-users), then:

1. **Ensure the new Operator has an Arctos Agent record**. [Search to find an existing Agent record](https://arctos.database.museum/agent.cfm), or follow the instructions on [How to Create Agents]({% link _how_to/create-agents.markdown %}) if no record exists yet. Make sure that the Agent record has a valid email address attribute and, if relevant, GitHub identifier attribute.
1. **Link the Agent to the Operator account**. Go to [Tools Directory > Agents & Users > Operator: Manage](https://arctos.database.museum/AdminUsers.cfm) and enter the TACC username given to you by the user, then click "edit" next to the search result where the authentication is listed as "TACC OAuth." On the next interface, click "add Agent" to search for and attach the correct Arctos Agent record.
1. **Create Operator**. Under the section of the interface labeled "Database User Status," click the button to "Create Operator"; note that this will not appear if a valid email address is not present in the user's Arctos Agent record. If you forgot to complete the step above, Arctos will remind you to connect an Agent record.

{% include tip.html content="Once you have created an Operator, they need permissions. See [How to Manage Permissions for Arctos Operators](/how_to/manage-permissions-operators) for details on assigning and managing operator permissions." %}
