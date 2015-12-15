Welcome to the PortageMud wiki!

So with Portage I have a present agenda and list of problems/projects/learning opportunities:

Moving the agenda etc. to Project_Manifest folder in the source. https://github.com/j3b4/PortageMud/tree/master/Project_Manifest

1. Clean Up - REFACTORING for Sanity (et la santé)
    1. **Continue [SEA NAVIGATION](SEA NAVIGATION)**
        1. overload "steer" so that it sets the course and then begins to move over time... (see delayed execeution tut)
        1. so I should be able to "steer N" and then the ship will sail N, slowly updating position periodically.
        1. Announce the upon sighting land OR better yet, automatically "landfall" when entering a coastal coordinate.
            1. that would stop me from blithely sailing inland.
    1. fix "look" on board so that it overloads "look" (refer to tutorial world bridge room for example)
        1. default look on board should display the view outside ship plus just the name of the ship room
        1. with arguments you can look only inboard or only out to sea
    1. store global position as a tuple of integers (or floats?)
        1. Using my forced "setpos" command I input the position as a string. - just clean this up.
        1. So also need to store position on objects as a tuple.
        1. object contents should all automatically inherit position. Ie. so that if a sailor jumps overboard at sea, they will end up in the sea rather than back in the room where they boarded or something.
        1. find out how to update the "globe" (my dictionary of coastal positions) whenever building rooms.
        1. on that note, add position property to ALL land and coastal rooms (but not ship rooms)
1. Implement boats.
    1. simple single-room vehicles
        1. DONE: players can enter and steer the boat around other rooms
    1. multi-roomed ships
        1. main deck, quarter-deck, the masthead, the bilge, state room, ward room, galley, gun deck etc...
1. Implement the Ocean
    1. **coastal waters** (Right now they are justt standard rooms and the boat can go anywhere)
        1. half land and half sea rooms. Characters can walk along the land part using land exits.
        1. boats traverse water-exits
        1. boats can transition from the coastal water to the high sea.  characters should not be able to without a boat
    1. **High Sea**
1. Implement Crew (npcs that sail or help you sail) 
1. Other Future Stuff
    1. Ship to ship combat
    1. Naval organization and ranking system
    1. Economy
    1. WIND & WEATHER at sea, on the coast, and inland