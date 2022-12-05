
# App Structure
Sub-modules of Chhaajaa are split into multiple apps, where each app works individually. Below is the list of app directory names in capitalization:

* BakBakGangIndex
* Blog
* Home
* Sahi-Salah
* Search
* Service

We have configurations related to deployment and application services:
* nginx
* gunicron

**Media and Static directories**: We are using AWS for images and media storage, but for local or dev environments, you can access these directories. A point to note here is that we have two directories for static files `{PROJECT_DIR}/static` and `{PROJECT_DIR}/chajaa/static`, so whenever you make any CSS or javascript changes then make sure you sync the all files in these directories.
* media 
* static 

# List of modules and pages
* **Modules** 
  * (Categories/Sections) Navigation menu
  * Footer Navigation menu
  * Social media links + icons (footer, Home Page)
  * Banners (dynamic homepage, CMS blog page)
* **Pages**
  * Home Page
  * Blog Page
  * Service-Finder Page
  * Chaajaa Peshkash or sub-page (bol- behen, bak-bak gang)
  * Sahi Salah Page

# Templates
The frontend build process involves structuring django templates across all the Chaajaa apps directories such as service,  sahi salah, blog, bak bakgang index, chaajaa (base directory), home, search. Each app has its own templates, models, and views.

We have drilled down the naming convention of templates in such a way that, it could be easy to understand at first sight. For example, we have blog_index_page.html and blog_page.html. As the name specifies that the blog list is available on blog_index_page.html and so as the blog_page. We have tried to use a very less amount of shared code in these templates so that it can be easy to enhance more features without altering any other component or page structure.

As the naming convention goes by, we have also kept the structure of URLs as such. For example,

**Results** = `https://url/blog/[blog-name]`

![blog1](https://user-images.githubusercontent.com/101792162/204727870-2c8432ff-53bc-4d7d-8913-fa7ec1a38312.png)

![blog2](https://user-images.githubusercontent.com/101792162/204727944-4f0d5719-c6f0-46e5-ab75-e7b65da36872.png)


# CMS

The Home page is the root page of the page tree. You can change the home view by settings>site.

![homerootpage](https://user-images.githubusercontent.com/101792162/204728845-234fd7c7-0542-4635-b390-63a5a6144208.png)

- **The section is required.**
<br><br>


**Site Menu**

To show or link pages in the menu section, you need to  add that page and check this option to make it visible on [chhaajaa.com](https://chhaajaa.com/)

![sitemenu](https://user-images.githubusercontent.com/101792162/204730190-012e1f2a-616b-40dd-804f-c4f527c10e2f.png)

**Snippet**: 
We have used the snippets model for extra data which can be used globally by any app or view service.
A list of these snippets are:
* Concerns
* Categories
* Locations
* Socials
* Arrey Dekho


## OTHER ASSETS
**Media**:- The images live inside the `dir/chaajaa/static/media` in the project directory. We have used the wagtail feature to compress the image quality and Redis servers for caching images and large data for making quick responses.


**Static**:- We have used CDN for most of the static files just to reduce the response time and kept it updated with the latest versions.

