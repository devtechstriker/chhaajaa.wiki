## Overview


Google Auth is used to enable users of the Wagtail admin to login with their Google email accounts. Documentation for the setup required for Google Auth is included here as well.

Having multiple sites in the same Wagtail instance means we only have one admin portal where all of the content is managed. However there are times where we would like to restrict content access to only the people working on that content.

For that purpose we have added the ability to whitelist email addresses in the Site Settings. Logged in users will only be able to view the content for a site if the email address they used to log in is on the whitelist for that site*.

To facilitate this, an Administrator needs to create user groups for each site and set the permissions and accessible pages for that group. After those groups are set up, whenever a new user logs in with a whitelisted Google email address they will automatically be added to the [site name] Editor group for that site and will only have access to the content for that site.

*Note: users with the Editor or Administrator role will always be able to see content for all sites, even if they are not in the site whitelist. Any users that were added with either of these roles before the Site Editor groups were added will still have access to all content. These roles will need to be removed from them to restrict their access.


## Adding User groups

The automatic group assignment described above requires specific groups to be created on the application. The name of the group is of utmost importance. These groups must be named after the Wagtail site that they will provide access to, using the format "[site name] Editors"

## Creating a group



1. In the Wagtail admin go to Settings > Groups > Add a group
2. Name the group using the format "[site name] Editors"
3. Check the permissions as per the screenshots below.
- In the "Page Permissions" section ensure that you add all Root Pages relevant for the site you wish to grant access to.
- If the documents, images and media are separated into collections by site then ensure you choose the correct collection for each
4. Submit the page by clicking "Add Group" at the bottom

[[home/techstriker/Desktop/site_admin_chaajaa1.png]]
[[ images/site_group_permissions.png ]]
[[ images/site_group_permissions_2.png ]]
[[ images/site_group_permissions_3.png ]]
[[ images/site_group_permissions_4.png ]]


