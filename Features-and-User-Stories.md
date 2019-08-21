Our final deliverable sports the following features:  

# Features

Here are some supported features:

# Collision Handling
Collision is handled in Destroyer scripts in Assets/Scripts. DestroyOnContact handles hazard boxes collisions. DestroyAtBoundary handles the boxes going off limit. DestroyOnTime handles destroying the object of explosion animation. DestroyAtTouch handles the death of the player object if the player touches an object who has this script attached. It is used for the sliding platforms and land mines. It makes sense that in these cases, the player dies and the platform/mines do not.

Demo: https://drive.google.com/open?id=1OUXzYKEV4XdxFHWrzsSyf49BtTBi4e_Z

# Movement and Spawning Handling
Spawning of hazards is handled in HazardSpawner.cs. Movement of hazards and projectiles is handled in Mover.cs. Movement of the fish and spawning of projectiles is handled in PlayerController.cs. Rotation of hazards is handled in RandomRotator.cs. Descriptions of functionality are all included in the scripts.

Demo: https://drive.google.com/open?id=1d01kdm7RlVNzaiFknRmL0C2dT4qOlC4X

# Pause Menu
Creates an overlay when the Escape button is pressed. Time and movement of player and camera are freezed when the game is paused. The pause allows the user to resume the game, change options and quit to main menu. The back-end call-backs of presses and slider changes are handled in the script PauseMenu.cs.

# Checkpoint Functionality
Checkpoints come in form of colliders whose collisions are handled by the script corresponding to the game in the checkpoint folder in Scripts. When the player collides with a checkpoint, game controller (StoryModeGameController or EndlessGameController depending on the game mode chosen) handles saving the positions of the player and camera. When the fish dies, fading animation happens and the fish re-spawns at the most recent saved position (this is handled by GameOver in the game controller).

# User Management User Stories
The functionality is illustrated in the Back-End User Management Illustration Section in the design document. Detailed specifications are given in the scripts themselves. Unit testing was performed on each class with the documentation present in the scripts (See FishBotClasses folder). The user management functionality (i.e. the classes in FishBotClasses) can also be reused in other environments that support user management.

# Main Menu User Stories  
## Login Screen Options  
Back-end is handled in LoginScreen.cs.At the login screen, which follows right after the landing page (which is handled by LandingPage.cs), a user has the following options:

#### Login  
A user can click on any of the selected users (which highlights them in the list view) and click the *"Login"* to log into the game as the selected user. This applies the selected user's presets and takes them to the main menu.

![LogIn](/Thumbnails/Login.jpg)(https://youtu.be/Oapm1PusmrQ)

#### New User Sign-Up  
One can sign up as a new user by clicking on the *"Sign Up"* button. This will bring up an input field, where users can enter a new username (supported characters are all English characters, no blank spaces allowed). Here, a user has two options: to either cancel or submit their changes, both of which will take them back to the login screen, where the user can then click on a user(potentially the newly signed user) and login.

Demo: https://youtu.be/FvBcXjqAIGU

#### Existing User Rename  
At the login screen, a user can click on an existing user to select them, then click on the *"Rename"* button to rename the selected user. This brings up an input field, similar to the sign-up one, where a user can submit a new *valid* username. Again, a user then has two options: to either cancel or submit their changes, both of which will take them back to the login screen, where the user can then click on a user and login.

Demo: https://youtu.be/p3DsKHlkVwU

#### Remove Existing Users  
At the login screen, a user can select any existing user and click on the *"Remove"* button to delete that user from the game. 
> While this is a controversial feature, it is assumed that this game is installed on a local computer and accessible to people who have a decent level of trust with each other :). We however realize that there might arise a need to remove this in the future, and we have accomodated for this potential change in our design.

Demo: https://youtu.be/phS0JeNkoiY

## Main Menu Options
Handled in MainMenu.cs.Once a user logs in, they get to the main menu where they have the following options: 
  
#### Play Story Mode
Handled in StoryChooser script. A user can continue their Story Mode progress by clicking on the *"Play"* button, then the *"Story Mode"* button on the next page. This typically takes them to their next unplayed level, (re)playing any dialogue scenes that precede that level.

#### Play Endless Mode  
Handled in StoryChooser script. A user can play the Endless Mode by clicking in the *"Play"* button, then the *"Endless Mode"* button on the page that follows. Endless mode allows users to infinitely dodge and destroy obstacles while accumulating a high score.  

#### View Leaderboard  
Handled in Leaderboard.cs.A user can click on the *"Leaderboard"* button to view the rankings of all existing users against each other, based on score. This ranking is shown in descending order of score.

#### Change Current User  
A user can click on the *"Change Current User"* button to go back to the login page, where all the login screen options explained above are available.

Demo: https://youtu.be/5_MW2-mX9Ic

#### Change User Settings  
Handled in OptionsMenu.cs. A user can click on the settings cogwheel at the top right corner of the screen to change their volume and brightness custom settings: 
* **Brightness**: A user can click on the brigthness slider handle and drag it left or right to either increase or decrease their in-game brightness.
* **Volume**: A user can click on the volume slider handle and drag it left or right to either increase or decrease their in-game volume.

Demo: https://youtu.be/aJqu7EbthJE