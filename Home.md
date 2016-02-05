Welcome to the swe681_game wiki!

### Gradle Eclipse Integration
- Install jdk 8, eclipse neon, and gradle 2.1.

- Set up environment variables for JAVA_HOME and GRADLE_HOME

- Install gradle eclipse plugin (https://marketplace.eclipse.org/content/gradle-ide-pack)

- In eclipse, set up your JDK. Window->Preferences->Java->Installed JREs. I just edited the JRE entry so it points to my JDK (renamed it to include jdk as well, its default name says jre in it).

- In eclipse, point gradle at your environment. Window->Preferences->Gradle

- On the front tab, change Gradle Distribution to 'Folder' and select your gradle installation directory.

- Expand Gradle in the list on the right side of the window and click on 'Arguments'. In here, set the java home execution environment to the jdk you have installed (JavaSE-1.8). If you have nothing in the drop down, you can click Configure EEs and set where JavaSE-1.8 points to there, just pick the jdk you configured above).

- Import this project into eclipse. If you want to test your setup above, create a new gradle project and run a gradle build task. If the build completes, you are good to go! Mine was failing so I had to do all this rigamarole to get it working.