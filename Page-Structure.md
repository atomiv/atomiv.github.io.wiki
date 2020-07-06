Please note: If the page added or deleted is the first item in the category/folder, then the _data.navigation.yml file needs to be updated as well.

(The page subtitle and suburl needs to be updated)

  subcategories:    
  - subtitle: foundation
    suburl: /framework/foundation/overview

-------------------------------------------------------------------------------------------------

1. To add a new page:

Go into the folder where you want to craete the page e.g.
content > _framework > big-data
or
content > _templates > angular

Create the page there with an .md extension e.g.
data-storage.md

Make sure that it is similar to the other pages e.g.:

title: Your Title
category: big-data

Note: category is the name of the folder the page is in.

Go into _config.yml

In the file find:

collections:
  framework:
    output: true
    order:
      - foundation/overview.md
      - foundation/principles.md

Note: collections can be 'framework, templates etc'.

Go into the collection e.g. framework:
Add the file name, and the folder the page is in, with the .md extension
The order of the page is based on it's location in the list of pages.
  
e.g. below the existing list of pages add
      - foundation/business-case.md

--------------------------------------------------------------

2. To move an existing page:

Go into _config.yml

In the file find:

collections:
  framework:
    output: true
    order:
      - foundation/overview.md
      - foundation/principles.md

Note: collections can be 'framework, templates etc'.

Go into the collection e.g. framework:
Add the file name, and the folder the page is in, with the .md extension
The order of the page is based on it's location in the list of pages.

e.g. below the existing list of pages add
      - foundation/business-case.md

------------------------------------------------------------------

3. To delete an existing page:

Delete the .md file from it's location
e.g content > _framework > foundation > overview.md

Go into _config.yml
In the file find:

collections:
  framework:
    output: true
    order:
      - foundation/overview.md (DELETE THIS LINE)
      - foundation/principles.md