# WP sidebar
Note that some themes support sidebar directly, and it is the easier approach to select a theme like that for your side when using sidebar. 

But sidebar can be added to a theme that does not support sidebar originally.

# Use sidebar from a theme
ColorMag is one of the themes that supports sidebar. 

## create a sidebar
Appearance->Widgets. Then you can add "Left Sidebar" or "Right SideBar".
![image](https://github.com/encgoo/wordpress/assets/6731270/90e8bd81-2d0e-4295-9e13-e393a901281b)

## show this side bar
Appearance->Theme. Customize the theme being used. 
Go to Global->Sidebar. In Default layout for pages only, pick the one that a left sidebar can be shown.
![image](https://github.com/encgoo/wordpress/assets/6731270/51dad472-2034-4157-836f-1945eee5390b)


# Add sidebar to a theme
If the theme itself doesn't come with sidebar, a sidebar can still be added, but the process is more involved.

Use the site editor to add a sidebar to a page. To do so, need to modify the Theme to support sidebar.

## page template
Here we want to add a sidebar to a page, so we need to modify the config/template of Page for this theme. To edit the Theme, select Appearance->Editor, then select Templates. Select the Page template. 
* Click the list view to see the blocks. 
* Select the content block and transform it into a Columns block.
* Select the Columns block, and from the top right conner select Block to change the parameters of this Columns block. Set Columns to 2. 
* Make sure the newly added column is the left one, if a left sidebar is desired. 
* Adjust the width of each column (30:70 for example)
![image](https://github.com/encgoo/wordpress/assets/6731270/d334b25e-1dad-4ee8-9231-16ff4720da34)
* Add content to the newly added column (as side bar).
** Select the column, and add blocks into it.

To make a sidebar, we can add a [navigation block](https://wordpress.com/support/wordpress-editor/blocks/navigation-block/).

## Navigation block
To add a block into another block, use the "+" button at the top left corner. Now tricky details here. When you select the Columns block, you can only add a Column block in it _first_. Then you can add a Navigation block into the Column block. It is tricky which block has been selected in the editor, the Columns, Column, or the Navigation block.

### block settings
_When the Navigation block is selected_, the right panel allows you to change the settings. 
![image](https://github.com/encgoo/wordpress/assets/6731270/239bbe59-b5c1-4832-89f4-b649377ea0d7)
One important thing is the orientation. Default to horizontal.

Open up the Advanced settings, and a name can be assigned to this Navigation block. Then this becomes a custom sidebar.

# Add sidebar to other page

# Edit existing sidebar


# Reference
[User guide](https://wordpress.com/support/site-editor/add-a-sidebar/).