# **Deployment**
Add the post script _unrealEpic_multiUser.sh_ in the same policy as the package. \
**Set the local admin in Parameter 4.** \
This will install both the LaunchAgent _com.epic.manifests.plist_ and the script _epicManifests_cp.sh_ in the correct locations. \
**XCode:** \
I use the App Store to install it. \
Agrements an hide the app script _xCode_agreements_hidetheapp.sh_ "Once per user per computer" \
If XCode is beeing used separatly to Unreal this might not work for you.

**LaunchAgent _com.epic.manifests.plist_** \
This will trigger the script. You don't want to run _epicManifests_cp.sh_ from Jamf otherwise Jamf will hang until Epic is being opened.

NOTE The script _unrealEpic_multiUser.sh_ works if UE is already installed. \
However use _removeUsersEpic.sh_ to remove the Users epic Library. It will also remove some of the Users Epic Games preferences \
**Set the local admin in Parameter 4.** \
If the Epic folder is already there _epicManifests_cp.sh_ will exit without moving the Manifests files and the apps won't sync.

I am aware it is not ideal to have a script waiting in the background as Epic might not be launched by the users but this is the best I could do. \
It works for us but might not for other organisations hence why I am making this public to have it tested and improved.

Feel free to log an issue if you have any suggestions to improve the above. \
I have logged a few already and this is still Work In Progress 🙂

TESTED on ARM/Intel, OS13, Laptop&Desktop, versions as follows: / Unreal Engine 5.3.1 / Epic Games Launcher 15.15.0
Also tested the _removeUsersEpic.sh_ _unrealEpic_multiUser.sh_ workfow in a Mac lab.