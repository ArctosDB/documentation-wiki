---
title: Manage Permissions for Arctos Operators
authors: Erica Krimmel, Teresa J. Mayfield-Meyer, Michelle Koo
date_updated: 2026-11-30
redirect_from:
  - /how_to/Manage-Permissions-Operators.html
  - /how_to/Manage-Permissions-Operators/
---

This guide describes how to manage Arctos access for your team of staff, students, and/or volunteers who assist with data entry or other collection data management tasks.

{% include tip.html content="See [How to Create Your Arctos Team](/how_to/create-your-arctos-team-users-and-operators) for instructions on setting up users for the first time." %}

## Assign Operator permissions

Once you have created an Operator, they need permissions. There are two categories of permissions: (1) permission to work with data for specific collections, and (2) permission to work with specific types of data. For example, an Operator with permissions for `UAM:Mamm` and `data_entry` can only enter basic catalog record data for the UAM:Mamm collection. If you have never assigned permissions, or it has been a while, refresh yourself by clicking "Read this before assigning roles to users" in the red box at the bottom of the _Manage Operator_ interface. Once you are ready to assign permissions follow these instructions:

1. In the green box at the bottom of the _Manage Operator_ interface, click "enable user management" and a table will appear. Permissions for roles are listed on the left and for collections on the right.
1. Choose the collection you want to grant this Operator access to and click the "Grant Access" button. The collection you selected and a "revoke" button will appear below. To grant access to another collection, repeat the process.
1. Choose the roles you want this Operator to have by selecting from the dropdown list and clicking "Grant Role." If you want to grant more than one role, repeat the process. All Operators should be assigned the `coldfusion_user` role. Any Operator can assign permissions that they have to any other Operator, which means that it is important to understand the power you are granting! [Read the role definitions before assigning roles](https://arctos.database.museum/Admin/user_roles.cfm).
1. Before the Operator can make full use of Arctos as you have assigned, they will need to log out of Arctos and log in again. Remind them that when logged in as an Operator, they will only see the collections to which they have access. To view data for more than those collections, they will need to search while logged in under a user account (local, GitHub, or Google).

### Recommended reading for various permissions

Operators need to understand the implications of the permissions they are granted, and to that end, we recommending reading Handbook pages related to the various roles. During the data migration process, Arctos staff typically use GitHub issues to assign readings to incoming users and document that they understand the implications of the permissions being granted. If you have access to the [data-migration repository on GitHub](https://github.com/ArctosDB/data-migration/issues) and find it helpful, you are welcome to use the same issue templates to assign readings to your own team members. Otherwise, the list of recommended readings is here:

Role | Recommended reading
--- | ---
`data_entry`, `manage_specimens`, `manage_records` | (1) [Sharing Data and Resources]({% link _documentation/sharing-data-and-resources.markdown %}), (2) [Understanding Cataloged Items]({% link _documentation/catalog.markdown %}#understanding-cataloged-items)
`manage_transactions` | (1) documentation for [Transactions]({% link _documentation/transactions.markdown %}), (2) documentation for [Accessions]({% link _documentation/accession.markdown %}), (3) [How to Create an Accession]({% link _how_to/create-an-accession.markdown %}), (4) documentation for [Permits]({% link _documentation/permits.markdown %}), (5) [How to Create and Edit Permits]({% link _how_to/create-a-permit.markdown %}), (6) documentation for [Loans]({% link _documentation/loans.markdown %}), (7) [How to Create a New Loan]({% link _how_to/create-a-new-loan.markdown %})
`manage_publications` | (1) documentation for [Publications]({% link _documentation/publications.markdown %}), (2) [How to Create a Publication]({% link _how_to/create-a-publication.markdown %})
`manage_agents` | (1) documentation for [Agents]({% link _documentation/agent.markdown %}), (2) [Creating Meaningful Agents]({% link _best_practices/agents.markdown %}), (3) [How to Create Agents]({% link _how_to/create-agents.markdown %})
`manage_taxonomy` | (1) documentation for [Taxonomy]({% link _documentation/taxonomy.markdown %}), (2) [How to Edit Taxon Records]({% link _how_to/edit-taxa.markdown %}), (3) [How to Manage Taxonomic Classifications]({% link _how_to/manage-taxonomic-classifications.markdown %}), (4) [How to Create Linnaean Taxa]({% link _how_to/create-taxa.markdown %})
`manage_locality` | (1) documentation for [Higher Geography]({% link _documentation/higher-geography.markdown %}), (2) documentation for [Locality]({% link _documentation/locality.markdown %}), (3) [How to Understand the Arctos Locality Model]({% link _how_to/understand-the-arctos-locality-model.markdown %}), (4) [How to Create a Locality]({% link _how_to/create-a-locality.markdown %}), (5) [How to Create a New Collecting Event for a Locality]({% link _how_to/create-a-new-collecting-event-for-a-locality.markdown %})
`view_container`, `update_container`, `manage_container` | (1) documentation for [Container]({% link _documentation/container.markdown %}), (2) [How to Start Object Tracking]({% link _how_to/start-object-tracking.markdown %}), (3) [How to Create and Edit Containers]({% link _how_to/create-and-edit-containers.markdown %})
`manage_media` | (1) documentation for [Media]({% link _documentation/media.markdown %}), (2) [How to Create Media]({% link _how_to/create-media-images.markdown %})

## Periodically review access

It is a good idea to periodically review who has access to do what for the collections you manage in Arctos. To review, go to [Tools Directory > Internal Settings > Manage Collection](https://arctos.database.museum/Admin/Collection.cfm) and:

1. Select your collection's GUID prefix in the dropdown menu, then click the "Go" button.
1. Scroll down to the bottom of the _Manage Collection_ interface to the "Collection Operator Summary" section.
1. Review each of the entries in the list of Operators.
1. Click on any username to manage that user's operator status and add/remove permissions.

### Locking and unlocking Operator accounts

When a member of your Arctos team leaves, **DO NOT** delete or alter the account or the user's Agent login name. Doing so will destroy their edit history and may have other unintended consequences. Instead, click on "Lock Account" in the [_Manage Operator_](https://arctos.database.museum/AdminUsers.cfm) interface. Doing this avoids the possibility of accidental or intentional data editing, while preserving the user's ability to be re-activated as an Arctos Operator in the future (e.g. if they later work at another collection that uses Arctos). Users whose accounts have been locked will not be able to log into Arctos. You can unlock an account by clicking on "unlock account" under the section of the interface labeled "Database User Status." Operators whose accounts are unlocked will regain their previous permissions. Note that Operator accounts automatically lock after 6 months of inactivity, so you may need to regularly unlock accounts for faculty or other occasional users of your collections on Arctos.

{% include caution.html content="Do not unlock an account unless you are fully aware of the circumstances under which it was locked and are (or are in communication with) the 'supervisor' of all collections to which the user has access. Assume all unlock requests are phishing attacks until proven otherwise." %}
