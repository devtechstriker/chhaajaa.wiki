## Webpage Interface
# Templates / CSS / JavaScript setup
Website templates UI rebuild for the following brands:

* Service
* Chaajaa Peshkash 
  - Bol-Behen
  - Bak- Bak Gang
* Sahi-Salah
* Blog

# List of features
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

# TEMPLATES:
Frontend build process involves structuring django templates across all the Chaajaa apps directories such as service,  sahi salah, blog, bak bakgang index, chaajaa (base directory), home, search - broken down into generic re-usable template files well as brand specific folder. e.g. dir/blog/templates

block - generic sahi-salah  files to be loaded via @include across any or all brand folders e.g.
dir/templates/blog/[brand-name]/blog_page.html => {% include "../block/faq_page.html" %}

- dir/templates/sahi-salah/block/testimonials=> {% for event in upcomingevent %}{% include "./sahi_salah_index_page.html" %} ...{% endfor %}
 
Results = https://url//blog-page/

![blog1](https://user-images.githubusercontent.com/101792162/204727870-2c8432ff-53bc-4d7d-8913-fa7ec1a38312.png)

![blog2](https://user-images.githubusercontent.com/101792162/204727944-4f0d5719-c6f0-46e5-ab75-e7b65da36872.png)

# CMS:

## General Rules:

Each brand must have a root page (Home page - A CMS default language is applied).

 - Choose a home page theme setting.

![homerootpage](https://user-images.githubusercontent.com/101792162/204728845-234fd7c7-0542-4635-b390-63a5a6144208.png)

- **The section index page is required.**
<br><br>


**Site Menu in Homepage**

In order for the blog to be site in menu homepage - a "site-in-menu-homepage" promotion settings needs to be applied.

![sitemenu](https://user-images.githubusercontent.com/101792162/204730190-012e1f2a-616b-40dd-804f-c4f527c10e2f.png)



