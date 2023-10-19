# Epic Games Launcher and Unreal Engine
Epic Games Launcher and Unreal Engine:
From the local admin, snapshot the install of both Epic Games Launcher (including updates) and Unreal Engine.
(Drag and drop didn't work for me)
Package should be around 20GB.
Install Unreal Engine 5 from the Epic Games Launcher.
NOTE An Epic Games account is required for the above. It is free to sign up.

Add the post script _unrealEpic_multiUser.sh_ in the same policy as the package. \
Set the local admin in Parameter 4. \
This will install both the LaunchAgent _com.epic.manifests.plist_ and the script epicManifests_cp.sh in the correct locations.

# XCode
I use the App Store to install it.
Agrements an hide the app script _xCode_agreements_hidetheapp.sh_ "Once per user per computer"
If XCode is beeing used separatly to Unreal this might not work for you.
