**> Born2Fish Task List <**

🆕 = backlog | 🚧 = in progress | ✅ = complete | ❌ = cancelled


**Main Tasks (Core)**

1.  Implement camera rotation with holding in right click 🆕
     * Get the camera to accurately center and rotate around the player
         *  Add a center point to the player and anchor it to the cam? 
      * Update the movement script to tell which way W,A,S,D should move the camera
         *  For example, if you rotate completely 180, W should now know that “forward” is “backward” 
            * (REFERENCE IS OLD SCHOOL RUNESCAPE)

1. Create the ability to "snag" a fish and use QTE to finally catch fish 🚧
      * Once E is pressed, the rod appears, but nothing happens, so the mechanic of a fish coming to the hook and catching it needs implemented
         * The mechanic will just to be to press a key (or random string of keys maybe?), and the fish will be caught 
         * _Potentially down the line add a % chance to catch the fish, and augment that based on how you upgrade your fishing rod_
      * As for now, once the fish is caught a counter will go up to confirm it's working until an inventory system is created0
         * add a state machine for fishing ! ! ! ! 

1. Boating! 🆕
   * Create the option to board the boat, and switch the camera view and player controller over to the boat until player gets out
   * Player will be able to get out and walk around the edge of boat to fish


**Later things to consider**

1. Inventory system
   * Pretty self-explanatory, need to create a simple inventory system to store the fish that were caught
1. What do do with said fish?
   * Do we sell 'em, collect 'em, or both?
      * I do not know yet
         * Fish-E-Dex? (catch em all)
1. Housing, Upgrades, Traders
   * Basically the bread and butter of a fishing game. A place to store your fish and display them.
   * A place to upgrade your rod and boat (maybe even the house)
   * Lastly, a place to trade your fish for money to afford above things





