Please note: If the page added or deleted is the first item in the category/folder, then the _data.navigation.yml file needs to be updated as well.

(The page subtitle and suburl needs to be updated)

  subcategories:    
  - subtitle: foundation
    suburl: /framework/foundation/overview


# To add a new page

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

Go into _data
Go into framework.yml or templates.yml

In the file find:

- title: Foundation
  url: foundation
  submenuitems:
    - page: Overview
      url: /framework/foundation/overview
    - page: Principles
      url: /framework/foundation/principles

Add your entry (the location of your page in the list will determine the page's location in the sidebar):
- page:
  url:


# To move an existing page

Go into _data
Go into framework.yml or templates.yml

In the file find:

- title: Foundation
  url: foundation
  submenuitems:
    - page: Overview
      url: /framework/foundation/overview
    - page: Principles
      url: /framework/foundation/principles

Change the order of the submenu item 
- page: 
  url:


# To delete an existing page

Delete the .md file from it's location
e.g content > _framework > foundation > overview.md

Go into _data
Go into framework.yml or templates.yml

In the file find:

- title: Foundation
  url: foundation
  submenuitems:
    - page: Overview
      url: /framework/foundation/overview
    - page: Principles
      url: /framework/foundation/principles

Delete the submenu item ('page' and 'url').