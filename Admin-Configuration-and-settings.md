## Overview

User is used to enable users of the Wagtail admin pannel to login with their User accounts. Documentation for the setup required for Admin Pannel is included here as well.

Having multiple sites in the same Wagtail instance means we only have one admin portal where all of the content is managed. However there are times where we would like to restrict content access to only the people working on that content.

For that purpose we have added the ability to whitelist email addresses in the Site Settings. Logged in users will only be able to view the content for a site if the email address they used to log in is on the whitelist for that site*.

To facilitate this, an Administrator needs to create user groups for each site and set the permissions and accessible pages for that group. After those groups are set up, whenever a new user logs in with a whitelisted Google email address they will automatically be added to the [site name] Editor group for that site and will only have access to the content for that site.

*<sub>Note: users with the Editor or Administrator role will always be able to see content for all sites, even if they are not in the site whitelist. Any users that were added with either of these roles before the Site Editor groups were added will still have access to all content. These roles will need to be removed from them to restrict their access.</sub>


## Adding User groups

The automatic group assignment described above requires specific groups to be created on the application. The name of the group is of utmost importance. These groups must be named after the Wagtail site that they will provide access to, using the format "[site name] Editors"

## Creating a group

1. In the Wagtail admin go to Settings > Groups > Add a group
2. Name the group using the format "[site name] Editors"
3. Check the permissions as per the screenshots below.
   - In the "Page Permissions" section ensure that you add all Root Pages relevant for the site you wish to grant access to.
   - If the documents, images and media are separated into collections by site then ensure you choose the correct collection for each
4. Submit the page by clicking "Add Group" at the bottom


![site_admin_chaajaa1](https://user-images.githubusercontent.com/101792162/204719372-ec49d0de-a3a2-46c3-96f4-88c0e36bbfd2.png)

![siteadmin_chaajaa2](https://user-images.githubusercontent.com/101792162/204719454-b0743668-b2e9-498b-9a93-e56316c453db.png)

![site_adminchaajaa3](https://user-images.githubusercontent.com/101792162/204719500-9cead42c-1dc8-49f2-9969-fb108bc4fbeb.png)


## Adding a new user
Only User added to a site will be granted access to that site when logging in admin pannel. New users will automatically be added to the [site name] Editors group for the site they have access to.

## Create User Using Command:
 `python manage.py createsuperuser`

1. In the Wagtail admin go to Settings > Site Settings
2. use the dropdown on the top right to select the site to grant access to
3. Scroll to the bottom of that page and add the new users  by Username
4. If your Google Client is still in Testing mode then ensure you add the new email address to the list of Test users in the GCP portal.
5. The user should now navigate to the site admin and try to log in with their admin pannel. Successful login will create their account and permissions can be further tweaked from there.

## Granting more access
When a user logs in for the first time they will only have access to the content for the site they logged in on. To extent their access they must be granted more permissions.

1. In the Wagtail admin go to Settings > Users
2. Find the user you need to change and click "Edit" below their name (this button is only visible when hovering over the user in the list)
3. Click on the "Roles" tab
4. Click the checkbox for the permissions you want to grant them
    - Editor: grants access to add, edit and delete content across all sites
    - Moderator: grants access to moderate pages across the site (Note this is not comment moderation)
    - Administrator: grants access to absolutely everything (including the Django admin)
5. Click "Save"

![chaajaauser](https://user-images.githubusercontent.com/101792162/204720279-827f1021-f055-4ca6-badd-17c50df7b118.png)