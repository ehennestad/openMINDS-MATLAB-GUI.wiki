The current repository needs a cleanup, and the main thing that will happen is that it will be split in two repositories as follows:

The first (**openMINDS-MATLAB**) will be a basic MATLAB implementation for creating instances of all the openMINDS schemas. It will contain the superclasses and support functionality for the MATLAB schema classes and a json-ld serializer. It will be moved the the [openMetadataInitiative](https://github.com/openMetadataInitiative) organisation on GitHub, and will be integrated with the openMINDS model repositories so that when updates happen on these, that will trigger a regeneration of all the MATLAB schema classes.

The second (**openMINDS-MATLAB-App**) will be containing the gui/app and a `MetadataCollection` class.

The command to start the app is `om.ModelBuilder`. It should open a window with menus where the user can create instances. At the moment, it is possible to create all the instances, but there are many things left to be done, e.g  side menu needs to be updated to show existing instance types in the collection, the display of instances in the table and graph viewer needs improvements, and the `MetadataCollection` class is not yet fully functional.

For the `structEditor.App` (to generate the input form for creating new instances), the following needs to still be resolved:
1) For many instance properties, the property value can be one out of many different openMINDS types.
2) For many instance properties, the property value can be an array of instances.

In MATLAB I am not sure how to easily implement these, especially the last one, but I have some ideas. In any case, this is where I see more work needed to be done on the structEditor in the short term.

The **openMINDS-MATLAB** is closer to being finished with a few remaining issues:

1) In order to allow instance properties to have different linked types, I created the proxy class `openminds.abstract.LinkedCategory` and in order to «hide» the proxy class from the user, I am using custom display logic as well as overriding the subsref/subsasgn methods of the `openminds.abstract.Schema` class. This is a pandoras box, as indexing into objects has so many different cases that needs to be handled, and yesterday I discovered that my implementation does not work well for arrays of objects/instances i.e `[person_array.familyName]` would not give me the expected result. This is one point where I need to reconsider how I am doing things.
2) The serialisation / deserialisation which I discussed briefly in this [issue](https://github.com/ehennestad/openMINDS-MATLAB/issues/4).