Please note: If the page added or deleted is the first item in the category/folder, then the _data.navigation.yml file needs to be updated as well.

(The page subtitle and suburl needs to be updated)

  subcategories:    
  - subtitle: foundation
    suburl: /framework/foundation/overview


# To add a new page

You can create a new .md page and add it to the relevant subfolder inside the "content" folder.
* If you're adding a page for framework, go to content > _framework
* If you're adding a page for templates, go to content > _templates

The .md pages should have title and category inside the header (see existing pages for examples).
* title is the title for the page
* category is the name of the folder where the page is located 

Then, to ensure that the page appears in the navigation, go to the relevant file and add your entry:
* If you're adding a page for framework, go to _data > framework.yml
* If you're adding a page for templates, go to _data > templates.yml


# To move an existing page

Go the the _data folder. 

Edit either framework.yml or templates.yml


# To delete an existing page

Delete the .md file from the content subfolder.

Go into _data
Go into framework.yml or templates.yml

Delete the entry.