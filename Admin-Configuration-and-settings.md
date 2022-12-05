## Overview

User is used to enable users of the Wagtail admin panel to login with their User accounts. Documentation for the setup required for Admin Panel is included here as well.


## Adding User groups

Here you can create a new group and assign permission to them. Currently, everybody can access and modify pages and content who os ever have login access. We have created two groups (Editor and Moderator), which restrict the user from login into the system.

## Creating a group

1. In the Wagtail admin go to Settings > Groups > Add a group
2. Check the permissions as per the screenshots below.
   - In the "Page Permissions" section ensure that you add all Root Pages relevant to the site you wish to grant access to.
   - If the documents, images, and media are separated into collections by site then ensure you choose the correct collection for each
3. Submit the page by clicking "Add Group" at the bottom


![site_admin_chaajaa1](https://user-images.githubusercontent.com/101792162/204719372-ec49d0de-a3a2-46c3-96f4-88c0e36bbfd2.png)

![siteadmin_chaajaa2](https://user-images.githubusercontent.com/101792162/204719454-b0743668-b2e9-498b-9a93-e56316c453db.png)

![site_adminchaajaa3](https://user-images.githubusercontent.com/101792162/204719500-9cead42c-1dc8-49f2-9969-fb108bc4fbeb.png)

![main_menu4](https://user-images.githubusercontent.com/101792162/205281165-d35cd9b1-e7fa-4b30-b317-a42a55ef886f.png)

## Adding a new user
Only users added to a site will be granted access to that site when logging in to the admin panel. New users will automatically be added to the Editors group for the site they have access to.

## Create User Using Command:
 `python manage.py createsuperuser`

1. In the Wagtail admin go to Settings > Site Settings
2. use the dropdown on the top right to select the site to grant access to
3. Scroll to the bottom of that page and add the new users  by Username
4. The user should now navigate to the site admin and try to log in with their admin panel. A successful login will create their account and permissions can be further tweaked from there.

## Granting more access
When a user logs in for the first time they will only have access to the content for the site they logged in on. To extend their access they must be granted more permissions.

1. In the Wagtail admin go to Settings > Users
2. Find the user you need to change and click "Edit" below their name (this button is only visible when hovering over the user in the list)
3. Click on the "Roles" tab
4. Click the checkbox for the permissions you want to grant them.
5. Click "Save"

![204720279-827f1021-f055-4ca6-badd-17c50df7b118](https://user-images.githubusercontent.com/101792162/205434295-3034a3fc-1d31-4d4a-bde3-77753367874c.png)


## Main Menu

Main Menu is basically known as Nav Bar. In this we add the link to an internal page And add link text may text which redirects us to the specific page. Add the new link to Main Menu using the admin panel.

Main Menu:

* Blog
* Home
* Sahi-Salah
* Service-Finder
* Chaajaa Peshkash


![main-menu](https://user-images.githubusercontent.com/101792162/205280902-68f5a8b0-2dea-4de7-9dc1-ec96b40c4f86.png)


![main-menu2](https://user-images.githubusercontent.com/101792162/205280982-15463429-e47a-43c6-9829-5ef17654b63a.png)


![main-menu3](https://user-images.githubusercontent.com/101792162/205280997-473dd361-5702-4bcd-9424-5ed6d44d11cb.png)


![main_menu4](https://user-images.githubusercontent.com/101792162/205281322-bf40a0f2-b520-4661-8508-bc54d424d93a.png)


# Redirect

Here you can add redirect links for the pages.

![redirect](https://user-images.githubusercontent.com/101792162/205291340-5272fc87-4fd7-418c-85eb-f5015958871c.png)



