To start off, you need a mod. If you create a new mod, you will be greeted by a blank Mod Viewer form like this.

![A Blank Mod Viewer](https://i.imgur.com/2dhPA7W.png)

Now, up at the top, where it says "New..." is the menu for creating new items.

![Creating things](https://i.imgur.com/5jf7Xkh.png)

If you click on the Aspect button in that menu, you'll be greeted by a blank Aspect Viewer form that you can fill in.

![A Blank New Aspect](https://i.imgur.com/LC6ueU3.png)

Now, the only completely necessary property to be filled is the aspect ID. In fact, you can't save the aspect without something being entered. If you supply your own icon in the correct folder, it'll be displayed on the left when you enter it's filename (minus the extension) in the icon field.

Now, most of these fields are pretty self-explanatory. Label is that it's shown as in-game, if it's blank, the ID will be used. The description can be as long or as short as you want it to be, but blank descriptions can display the contents of another random description instead of being blank in-game. Hidden aspects are not shown to the player in the aspect lists displayed in various locations. If No Artwork Needed is enabled, the game won't even try to load an icon for the aspect. This should only be true when the aspect is hidden.

Induces is an a list of Recipe IDs that can be triggered as a situation whenever a recipe finishes with this aspect in the list. Examples include the Heart induction situation that provides a free vitality whenever a recipe concludes and contains Heart. If a chance is not supplied, it will default to a 100% chance of triggering. Additional should almost always be true. That's that allows the induction situation to pop up alongside the verb being used instead of taking it over.

And then there's extends. Extends is a fun one. Whatever aspect ID you put in there (or element ID, if you want to convert it into an aspect... which may cause some very !!FUN!! issues) will be used as a template in order for you to override its values with the ones you're supplying. The inductions property, on the other hand, can be overridden, extended, or removed from. Multiple mods can extend and remove the same item's inductions property without having to override the property entirely. In case you want to use multiple mods that add events to aspects. If two mods try to remove the same induction, the second removal will be discarded since it's already removed.

Once you've filled in the aspect and you're satisfied with what you've got, you can hit the OK button to save your aspect. If you've otherwise decided to toss it, you can click the X at the top or the Cancel button.