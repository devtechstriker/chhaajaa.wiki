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


# CSS/JAVASCRIPT & OTHER ASSETS:

### Editing SCSS/JS:
**Requirements** - https://nodejs.org/en/download/

node -v (Globally installed) npm -v (Globally installed) package.json

Apply your changes on the style or js file accordingly. Open your terminal and navigate to the [local project dir]/chaajaa Run -

npm i (Will generate package-lock.json mapping file - you can delete this file whenever you like)
npm run build

## HTML:-
HTML class naming style uses BEM naming convention. Read more https://en.bem.info/methodology/quick-start, http://getbem.com/introduction/

All .html files live inside app folders dir/[app]/templates/ and are broken down by brand name folders as outlined under TEMPLATES.


## CSS:-
We use CSS extension SASS/SCSS. Read more https://sass-lang.com/ All .scss files live inside the dir/chaajaa/static/styles and are broken down by brand name folders. SASS naming & folder style uses SMACSS naming convention. Read more https://smacss.com/book/

SMACSS naming & folder style

[brand-name]/modules/[feature-name] _boge-page.scss _blog-page.scss

[brand-name]/utils/_variables etc. _normalize.scss - With generic browser default css styles [brand-name].scss - Imports individual or folder/sub-folder wildcard

## JS:-
We use webpack module bundler to combine sass, javascript files. Read more https://webpack.js.org/concepts/

All .js files live inside the dir/chaajaa/static/js and are broken down by brand name files.

We import brand base style into a JS brand file.

The webpack.config.js contains the js entry files for each brand.

The bundler outputs files into dir/chaajaa/static/_dist folder - these files are loaded via the script tag inside dir/chaajaa/templates/base.html

We have set a django content static path called STATIC_URL in order to get the asset directory as well as load the theme. slug string for each brand js file name. See dir/chaajaa/context_processors.py


## OTHER ASSETS
**Images**:- The images live inside the dir/chaajaa/static/images and are broken down by brand name folders. Image icons, static background images are often compressed into 1 named "image sprite" and used css positioning so that we can optimize the loading of images. Read more https://css-tricks.com/css-sprites/


**Font**:-The fonts live inside the dir/chaajaa/static/fonts and are broken down by brand name folders. These fonts are mostly loaded inside fonts.scss and manually base64 encoded. See https://www.base64encode.org/ Some brands use the Google fonts in which case you will see the @import "font url" inside the base styles. See https://fonts.google.com/


