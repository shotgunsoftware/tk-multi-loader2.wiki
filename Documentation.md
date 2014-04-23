The purpose of the loader is to make it easy to navigate *Published Files* in Shotgun and add these 
published files to your open scene.

<center>
![screenshot](images/loader.png) 
</center>

If you are working in Maya, you may reference or import a published file. If you are working in Nuke,
you may import the contents of a published nuke script or create a read node in your currently open scene.
Each application and file type will have a different set of actions that are applicable.

Once content has been loaded in to your scene, you can use the Toolkit Breakdown app to manage that content,
get a visual indication when it goes out of date because a new version has been published and update your
current scene to use the new available version.  

## Overview

The loader consists of a tree view on the right hand side, a publish overview area in the middle
and a collapsible details section on the right:

<center>
<img src='images/overview.png' class='drop-shadow'>
</center>

### The tree view

Use the tree view on the left to quickly locate the Shot or Asset or Task that your are looking for. 
If you know the name of the item you are looking for, you can type it into the search area and only
items matching your search phrase will be shown in the tree. As soon as you start typing, a blue bar
will be shown around the tree, indicating that you are no longer viewing the full tree, but a subset
of the items in the tree, based on your search phrase. All nodes in the tree will be automatically
expanded as you start searching. For convenience, if you right click the tree, you'll find options 
to expand or collapse all nodes in the tree.

### Navigation

On top of the tree view, you'll find three navigation buttons.

<center>
<img src='images/buttons.png' class='drop-shadow'>
</center>

If you click the home button, the loader will automatically navigate to the Shot or Asset
representing your current work area. This is handy if you want to quickly load something that 
relates to the work you are currently doing. On startup, this is also the location the loader
will show by default.

When you select different items in the tree view, a history is built up over time. This can be navigated
using the back and forward buttons, just like a browser. 

### Looking at publishes

Once you select an item in the tree, the available publishes will be shown in the publish area in the 
middle of the UI. Each item
in this view represents the most recent item in a stream of publishes, so you may for example see 
version 15 of a texture, meaning that there are 14 previous version in the version history for this item.

If you only want to view items of a certain type, you can use the filter panel on the bottom left
to quickly hide or show publishes. You'll also see a summary next to each type in the list, indicating
how many publishes of each type was found for the currently selected tree item.

### Bringing a publish into your scene

If you want to bring version 15 into your scene, simply double click it and the loader will execute the 
*default action* for the publish. There may be more than one way to add an item to your scene (for example
in Maya you may want to either refence or import another maya file into your scene). In this case, click
the *actions* dropdown menu on the publish to see all available options.

<center>
<img src='images/actions.png' class='drop-shadow'>
</center>

If you select a Shot or Asset instead, there will be options to show that item in Shotgun or in the File system.

### Working with older publishes

If you open up the right hand side detail pane, you will see all the version history for your selected publish.
This makes it possible to load in an older version is this is desirable - simple select it in the version history
and use its action menu to load it in, just like the publishes in the main view.

### Associated review

If a publish has an associated review version, you will see a play button appearing in the detail pane. Clicking
this will launch screening room in a web page, allowing you to quickly see or add notes to the version, as well
as playing back the associated review quicktime. 


## Configuration

