The purpose of the loader is to make it easy to navigate *Published Files* in Shotgun and add these 
published files to your open scene.

<center>
![screenshot](images/loader.png) 
</center>

### Where do publishes come from?

Publishes are records in Shotgun, each representing a file on disk or a sequence of files (like a sequence 
of images for example). Publishes can be created by any application, but are typically created in Toolkit
by a Publishing App, such as our Multi Publish App. 

Publishing is a process of sharing, where a version of something goes from a work in progress to something
that is meant to be passed down the pipeline. Typically, when you publish something, additional files are 
generated so that the published file can be picked up by various actors downstream. 

Once the publishes have been created, they can be loaded in by other people in the pipeline. This is
where the loader comes in. The loader will let you browse the publishes stored inside Shotgun in a 
way which is reminiscent of a file system browser. 

If you are working in Maya, you may select a publish and then create a Maya reference or import it into your scene. 
If you are working in Nuke,
you may import the contents of a published nuke script or create a read node in your currently open scene.
Each application and file type will have a different set of actions that is applicable.
Once content has been loaded into your scene, you can use the Toolkit Breakdown app to manage that content,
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
items matching your search phrase will be shown in the tree. 

<center>
<img src='images/search.png' class='drop-shadow'>
</center>

As soon as you start typing, a blue bar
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
will show by default. When you select different items in the tree view, a history is built up over time. 
This can be navigated using the back and forward buttons, just like a browser. 

### Looking at publishes

Once you select an item in the tree, the available publishes will be shown in the publish area in the 
middle of the UI. Each item
in this view represents the most recent item in a stream of publishes, so you may for example see 
version 15 of a texture, meaning that there are 14 previous versions in the version history for that item.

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

If you select a Shot or Asset folder object instead, there will be options to show that item in 
Shotgun or in the File system.

### Working with older publishes

If you open up the right hand side detail pane, you will see all the version history for your selected publish.
This makes it possible to load in an older version is this is desirable - simple select it in the version history
and use its action menu to load it in, just like the publishes in the main view.

### Associated review

If a publish has an associated review version, you will see a play button appearing in the detail pane. Clicking
this will launch screening room in a web page, allowing you to quickly see or add notes to the version, as well
as playing back the associated review quicktime. 

<center>
<img src='images/screening_room.png' class='drop-shadow'>
</center>

## Configuration

The loader is highly configurable and you can set it up in many different ways. The two main areas of configuration is
the setup of what to display in the tree view and how to control which actions. For technical details, please see the 
configuration section further down in the documentation. This section gives a mere brief overview.

### The tree view

The treeview is highly configurable and you can control the content of the various tabs using standard Shotgun filter
syntax. Each tab consists of a single shotgun query which is grouped into a hierarchy. You can add arbitrary filters
to control which items are being shown, and you can use the special keywords `{context.entity}`, `{context.project}`,
`{context.step}`, `{context.task}` and `{context.user}` to scope a query based on the current context. Each of these 
keywords will be replaced with the relevant context information, either `None`, if that part of the context is not
populated or a standard Shotgun link dictionary containing the keys id, type and name. 

### Filtering publishes

It is possible to apply a shotgun filter to the publish query that the loader carries out when it loads
publish data from Shotgun. This is controlled via the `publish_filters` parameter and can be used for example
to hide publishes that have not been approved or where their associated review version has not been approved.  

### Managing actions

For each application that the loader supports, there is an actions hook which implements which actions
that are supported for that application. For example, with something like Maya, the default hook will
implement the `reference`, `import` and `texture_node` actions, each carrying out specific maya commands
to bring content into the current Maya scene. As with all hooks, it is perfectly possible to override and change these, and it
is also possible to create a hook that derives from the built in hook, making it easy to add additional actions
to a built-in hook without having to duplicate lots of code.

Once you have defined a list of actions in a hook, you can then bind these actions to Publish File types. For 
example, if you have a Publish File type in your pipeline named "Maya Scene" you can bind this in the configuration
to the `reference` and `import` actions that are defined in the hook. By doing this, Toolkit will add a reference
and an import action to each Maya Scene publish that is being shown. Separating the Publish Types from the actual 
hook like this makes it easier to reconfigure the loader for 
use with a different publish type setup than the one that comes with the default configuration.  

By using inheritance in your hook, it would be possible to add additional actions to the default hooks like 
this:

```python
import sgtk
import os

# toolkit will automatically resolve the base class for you
# this means that you will derive from the default hook that comes with the app
HookBaseClass = sgtk.get_hook_baseclass()

class MyActions(HookBaseClass):
        
    def generate_actions(self, sg_publish_data, actions, ui_area):
        """
        Returns a list of action instances for a particular publish.
        This method is called each time a user clicks a publish somewhere in the UI.
        The data returned from this hook will be used to populate the actions menu for a publish.
    
        The mapping between Publish types and actions are kept in a different place
        (in the configuration) so at the point when this hook is called, the loader app
        has already established *which* actions are appropriate for this object.
        
        The hook should return at least one action for each item passed in via the 
        actions parameter.
        
        This method needs to return detailed data for those actions, in the form of a list
        of dictionaries, each with name, params, caption and description keys.
        
        Because you are operating on a particular publish, you may tailor the output 
        (caption, tooltip etc) to contain custom information suitable for this publish.
        
        The ui_area parameter is a string and indicates where the publish is to be shown. 
        - If it will be shown in the main browsing area, "main" is passed. 
        - If it will be shown in the details area, "details" is passed.
        - If it will be shown in the history area, "history" is passed. 
        
        Please note that it is perfectly possible to create more than one action "instance" for 
        an action! You can for example do scene introspection - if the action passed in 
        is "character_attachment" you may for example scan the scene, figure out all the nodes
        where this object can be attached and return a list of action instances:
        "attach to left hand", "attach to right hand" etc. In this case, when more than 
        one object is returned for an action, use the params key to pass additional 
        data into the run_action hook.
        
        :param sg_publish_data: Shotgun data dictionary with all the standard publish fields.
        :param actions: List of action strings which have been defined in the app configuration.
        :param ui_area: String denoting the UI Area (see above).
        :returns List of dictionaries, each with keys name, params, caption and description
        """

        # get the actions from the base class first
        action_instances = super(MyActions, self).generate_actions(sg_publish_data, actions, ui_area)
        
        if "my_new_action" in actions:
            action_instances.append( {"name": "my_new_action", 
                                      "params": None,
                                      "caption": "My New Action", 
                                      "description": "My New Action."} )
    
        return action_instances
                

    def execute_action(self, name, params, sg_publish_data):
        """
        Execute a given action. The data sent to this be method will
        represent one of the actions enumerated by the generate_actions method.
        
        :param name: Action name string representing one of the items returned by generate_actions.
        :param params: Params data, as specified by generate_actions.
        :param sg_publish_data: Shotgun data dictionary with all the standard publish fields.
        :returns: No return value expected.
        """
        
        # resolve local path to publish via central method
        path = self.get_publish_path(sg_publish_data)
        
        if name == "my_new_action":
            
        
        else:
            # call base class implementation
            super(MyActions, self).execute_action(name, params, sg_publish_data)
        
        
        if name == "texture_node":
            self._create_texture_node(path, sg_publish_data)
                        
```
  
We could then bind this new action to a set of publish types in the configuration:

```yaml
action_mappings:
  Maya Scene: [import, reference, my_new_action]
  Maya Rig: [reference, my_new_action]
  Rendered Image: [texture_node]
```

By deriving from the hook as shown above, the custom hook code only need to contain the actual added 
business logic which makes it easier to maintain and update.

