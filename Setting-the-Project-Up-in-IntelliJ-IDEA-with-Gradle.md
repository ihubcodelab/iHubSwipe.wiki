In order to get working on this project, it's important to know how to get a good development environment setup on your machine. The steps we will follow here will show you how to get working in IntelliJ IDEA. This may not be the best way, but it should at least work.

1.  Clone the repository to some folder on your machine

2. Open IntelliJ, and select `Import Project`, and select the folder titled `swipe` to import (not iHubSwipe!).

3. Select the Gradle option under `Import project from external model`

4.  On the next page, select the 'Use auto-import' box and make sure the Gradle JVM is set to your local copy of the JDK (should be 1.8) and not 'Use Project JDK'. Also double check that `Offline work` under `Global Gradle Settings` is NOT checked.

5.  From there, just let the IDE do its thing for a little bit, then we can make some build scripts. In the upper right corner of the screen (next to the Build button), there is a blank drop down box that when clicked will give you an 'Edit Configurations' option, which you should take.

Next, select Gradle from the list of defaults, and for the Gradle Project Field, use the folder looking icon (not the ... icon!) to select our project, `swipe`. One selected you can add a task to `Tasks`, and it should autocomplete for you. There are a few different tasks you could write scripts for, or you could even combine a couple! Look into how Gradle works if you want to learn more.

The tasks you will want for sure are `run` and `shadowJar`; you should make a Gradle script for each of them. Run is pretty self-explanatory, shadowJar will create a jar file that can be run on other machines, this is what you want to distribute. The outputted jar will be found at `swipe/build/libs/iHub Swipe.jar`

### NOTE
Change the version number with significant releases, found in the `Main.java` file and in the `build.gradle` file
