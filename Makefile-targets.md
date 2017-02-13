The following Makefile commands are available:

| Command            | Description                      |
|:------------------:|:--------------------------------:|
|`make github`       | Pulls latest updates from *common-robotics*, *FRC-2017* and *object-tracking* repos on github (must be connected to *TASGUEST*)|
|`make robot`        | Pushes the latest updates to all the Raspis on the robot (must be connected to *turtlenet* |
|`make reboot`       | Reboots all the Raspis on the robot (must be connected to *turtlenet* |

Makefile commands can be combined, e.g., `make robot reboot`.