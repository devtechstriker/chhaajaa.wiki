## General Rules And Pages:
1. Pages follow a tree-like structure where the home is the root page followed by other child pages.
   For example, home>blog>blog detail page.
2. Each page is split into sections to add and show relative content.
3. We have tried to keep the field options, so we can show or add content accordingly.
4. All the styling of the pages is managed in .css files(custom.css, chaajaa.css .etc) in the '/static/css' directory.

You can replace the home page with another page from settings>sites.

### 1. Home Page:
This page is the Landing page and Home Page. All the pages include the navigation bar - Blogs, Service Finder, Sahi-Salah, Chaajaa-Pashkash, etc. The Home Page model has a relation to the Blog Page, ServiceFinder and Sahi-Salah Pages. 
Query sets and filters to model data are defined on separate pages. Hyperlinks have been created to access the pages.

### 2. Service-Finder Page:
The Service-Finder page provides Online Consultation for SRH issues. Create the snippet and add the different types of models to the relationship between the Service page and filter the data using Tags, Categories, and Locations.

### 3. Blog Page:
Chaajaa's main focus is on their blogs. The blog has one main index page under which we can add multiple blogs (parent with many children). Currently, we can add blogs and view blogs in both English and Hindi. We have also added support for search and filtering to the blog posts. Blogs contain text, images, embedded videos, social media links, and references to external articles.

### 4. Sahi- Salah Page:
Sahi Salah Page contains information about upcoming events hosted on Chaajaa. The page has a banner with a 'Notify' button which can be set to an external link, testimonials, and FAQ sections. Add events using the 'Upcoming Events article' child page under the 'Sahi Salah index page'.

### 5. Chhaajaa Peshkash:
We have Bol Behen and Bak Bak Gang under this. We have added separate sections for each type of content. We have also added support for social media platforms such as Facebook, Youtube, Whatsapp .etc. Apart from this, we have added separate testimonials and faq sections for each page.