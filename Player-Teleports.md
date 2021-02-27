# Player Teleports
Player Teleports is an optional plugin tool for our other tools to use. This holds a list of transforms that other tools (Like [EasyDoors](https://github.com/VrcUdon/UdonVR-Toolkit/wiki/Easy-Doors)) can hook into and can make it easier to keep track and edit all of your world's teleport positions, all from 1 location. You can choose not to use Player Teleports and our other tools will ignore it's functionality.

## Adding the script to your world
Make a `new Empty GameObject`, click on `Add Component` and navigate to `/UdonVR/Tools/Player Teleports` or search `Player Teleports`.

![](https://github.com/VrcUdon/UdonVR-Toolkit/blob/main/.github/PlayerTeleports/AddCom_PlayerTp.png?raw=true)

Click on `Convert to UdonBehaviour` to make this script work with Udon.

![](https://github.com/VrcUdon/UdonVR-Toolkit/blob/main/.github/PlayerTeleports/Convert_PlayerTp.png?raw=true)

the script should now be on your GameObject with no warnings.

![](https://github.com/VrcUdon/UdonVR-Toolkit/blob/main/.github/PlayerTeleports/PlayerTp.png?raw=true)

## How to use Player Teleports
Using Player Teleports should be simple and straightforward.

Just `add a GameObject` into `Transforms` and now there should be Find and Edit buttons that show up next to your GameObject.

- `Find` will move your camera to the object.

- `Edit` will allow you to edit the location of that object from within the Player Teleports script.

How these are used differs from what tool you're using it with, and will be covered in the documentation of those tools.