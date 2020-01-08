## Before Kickoff:
1. Update IntelliJ
   1. Download the new installer from [the IntelliJ IDEA CE website](https://www.jetbrains.com/idea/download/)
   1. Run the installer. It will prompt you to uninstall the old version. Do so.
   1. Create all file associations, *[other settings that I forget about]*
   1. Run IntelliJ and set the theme to dark mode (Darcula)
1. Update PyCharm
   1. Download the new installer from [the PyCharm Community Edition website](https://www.jetbrains.com/pycharm/download/)
   1. Run the installer. It will prompt you to uninstall the old version. Do so.
   1. Create all file associations, *[other settings that I forget about]*
   1. Run PyCharm and set the theme to dark mode (Darcula)
1. Update Chrome
1. Ensure that Git Bash is updated
   1. Right-click
   1. Open file location
   1. Open the `ReleaseNotes` file and make sure the version in it is the same as the latest version on the [Git Bash website](https://gitforwindows.org)
   1. If not, download the latest version from [the Git Bash website](https://gitforwindows.org) and install it
      1. Ensure that the option about making it accessible to other tools is the middle, moderate option
      1. Ensure that the end-of-line settings are the middle (checkout as-is, commit Unix-style)
1. Install the correct version of Java (as of now, it is Java 11)
   1. Open a command prompt and check the current version of Java (`java -version`)
   1. If it's not the same as the latest version on the [Java 11 website](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html), download and install the latest version using the Oracle account in our LastPass.
   1. Add Java to the system PATH
      1. Search "env" in the Start menu and select "Edit the system environment variables"
      1. Click "Environment Variables" (in the Advanced tab)
      1. Find "Path" in the "System variables" section and click "Edit" under it
      1. Delete old entries that look like they are Java (if they include `jdk`, `java`, `oracle`, or similar terms)
      1. Add a path by clicking "New" and adding the bin directory of your new Java installation (the current path is `C:\Program Files\Java\jdk-11.0.5\bin`)

## After Kickoff:
1. Download the FRC Game Tools (as of 2020, found [here](https://www.ni.com/en-us/support/downloads/drivers/download.frc-game-tools.html), but one can otherwise search "frc game tools `<year>`")
   1. Use the activation code from our head mentor's account on [firstinspires.org](firstinspires.org)
1. Install the FRC Radio Configuration Utility on at least one laptop (you'll need this to flash the radio in the Kit of Parts and old radios you want to reuse). Google "FRC radio configuration utility [year]" to try to find it; its online location seems to be variable from year to year.
1. Install WPILib tools on all the drive laptops, either by creating a GradleRIO project and running `.\gradlew installAllTools` **or** using the WPILib installer (install just for the current user, and make sure to uncheck everything except "Tools and Utilities" and maybe? "WPILib Dependencies"). Don't try to use both; doing so is reputed (by other teams) to occasionally cause some issues.