## General Rules And Pages:
1. Pages follow a tree-like structure where the home is the root page followed by other child pages.
   For example, home>blog>blog detail page.
2. Each page is split into sections to add and show relative content.
3. We have tried to keep the field options, so we can show or add content accordingly.
4. All the styling of the pages is managed in .css files(custom.css, chaajaa.css .etc) in the '/static/css' directory.

You can replace the home page with another page from settings>sites.

### 1. Home Page:
This page is the Landing page and Home Page. All the tabs include the Navigation bar. For example (Blogs, Service Finder, Sahi-Salah, Chaajaa-Pashkash), etc. The Home Page model is the relation to the Blog Page, ServiceFinder and Sahi-Salah Pages. Query sets and filters to model data are defined on separate pages. Hyperlinks have been created in this, due to which we can access the separate page.

### 2. Service-Finder Page:
Service -Finder Page is used to concern our problems. And they provide the solution. Create the snippet and add the different types of models to the relationship between the ServicePage and filter the data using Tags, Categories, and Locations.

### 3. Blog Page:
Chaajaa's make focus is on their blogs. So, we have a blog index page under which we can add pages blog. Viewers can visit and read the content in the language of their choice. Currently, we have added a blog in both English and Hindi. We have also added support for searching and filtering. In the blog, we have added embedded videos, social media links, and references so that we can read and understand the blog well.

### 4. Sahi- Salah Page:
Sahi Salah Page is adding the banner images and on the banner images to add the Notify button go to the Social Media.
Sahi Salah Page is basically used to add the Event using UpcomingEventPage.User Perform the CURD operation of the admin panel or Create the Upcoming and Past Events using Sahi -Salah Page. We also have sections for Testimonials and FAQs.

### 5. Chhaajaa Peshkash:
We have Bol Behen and Bak Bak Gang under this. We have added separate sections for each type of content. We also added support for social media platforms such as Facebook, Youtube, Whatsapp .etc. Viewers can visit other platforms to explore us. Apart from this, we have added separate testimonials and faq sections for each page.