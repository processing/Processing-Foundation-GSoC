# Google Summer of Code 2019 — Final Report

**Author:** Deeraj Theepshi

*Originally published on [Medium](https://medium.com/@deerajtheepshi/google-summer-of-code-2019-final-report-59513df76c72). Archived from the [Wayback Machine snapshot](https://web.archive.org/web/20210717164639/https://medium.com/@deerajtheepshi/google-summer-of-code-2019-final-report-59513df76c72).*

---

**Maintenance of Android mode: SDK Downloader/Updater, Emulator, Library Structure for Processing Android**

![Google Summer of Code and Processing logos side by side](images/deeraj-1.png)

## **Introduction**

This article talks about my work, the UX designs, new features implemented, the difficulties faced in achieving the goals, the significance of my mentors, and my complete Summer of Code experience.

At this point it is important to thank my mentors, Crisitan Mosquera, Sarah Lensing and Andres Colubri for helping and guiding me throughout the last 3 months. Crisitian Mosquera, worked together and helped me with day to day queries, weekly testing of my changes, etc.

My project consisted on revamping the current Android mode by improving the Android SDK installation and update process. In addition, the emulator section of the project received a needed upgrade that allows users to create multiple emulators with independent hardware images. This feature allows access to different screen sizes and resolution providing users with the capabilities to do more advanced graphics development and UX design. Users can now run multiple emulators at the same time. I will be discussing these implemented updates together with details about my learning journey and challenges encountered during this assignment. A more technical aspect on how the code works is provided in a technical report document mentioned below.

Project fork and work Repository: [DeerajTheepshi/processing-android](https://github.com/DeerajTheepshi/processing-android/)

## **Community Bonding Period**

This was the initial stage of the coding period where I explored the relevant source code that will undergo changes. During this period the we defined and divided the project into three milestones:

1. Milestone 1: SDK Installer and SDK Updater
2. Milestone 2: Emulators.
3. Milestone 3: Library Structure and Restructuring processing code base.

We decided precisely on what to contribute to each of these milestones. Our primary communication channels were Email, Google Docs, Gitter and monthly Hangout calls.

## **Milestone 1**

**SDK Installer:**

Processing-Android’s SDK installer allowed users to download Android 26, and older SDK Tools even when new and updated versions of the same were available. My work enables users to download the most recent version of all SDK Tools. We also decided to decouple emulator installation from the SDK installer reducing the initial footprint of the Android mode. The emulator received it’s own installation workflow as it will be discussed in the few lines below.

The basic UX flow we designed for this section is as follows:

1. Inform the user about missing SDK and provide them with 2 options, either to download a new SDK Automatically, or to locate it manually.
2. On choosing download automatically, PDE starts to query for packages and fetches the most recent ones. The user is then presented about all the packages that will be downloaded. They are also provided with an option to change the default installation folder. This is followed by downloading the SDK tools, Certificate acceptance and a successful startup of the editor.
3. On choosing locate manually, the users are presented with a file chooser where in they have to locate their “android/sdk” folder. This is followed by a successful startup of the editor if all files are valid.

**Work branch:** [android-0274-v4.1.0-beta3](https://github.com/DeerajTheepshi/processing-android/tree/android-0274-v4.1.0-beta3)

**Related PRs:**

1. [[FIX] Download Links:Most Recent Version, Remove Redundant code](https://github.com/DeerajTheepshi/processing-android/pull/1)
2. [[FEAT] Pre-Downloader window, Path Selection for install, New UX](https://github.com/DeerajTheepshi/processing-android/pull/2)
3. [[FIX] Locate SDK-Check for any platform > 26](https://github.com/DeerajTheepshi/processing-android/pull/6)

![Cannot find an Android SDK dialog with Download SDK automatically and Locate SDK path manually buttons](images/deeraj-2.png)

![SDK download window listing Android SDK packages to download and an installation path selector](images/deeraj-3.png)

![File chooser dialog titled Choose the location of the Android SDK](images/deeraj-4.png)

*A)SDK Missing Window. B)Automatic Downloader C)Locate Manually*

**SDK Updater**

Processing Android’s updater lacked certain features. Users always had to update all the packages or not update at all. Since the aim of this project is to keep the sketch updated, it also required that we allow users to update their platforms. It also had UX issues where the progress bar was not quantitative but was in indeterminate mode. Apart from this, the milestone involved check for internet availability during updates and other minor UX changes.

The basic UX flow we designed for this section is as follows:

1. User opens Android > SDK Updater.
2. Updater queries and returns the user with a window which has 2 tabs.
3. Tab 1 has updates for SDK Tools like emulator, build tools etc, represented in a table format.
4. Tab 2 has updates specific for platforms represented in a table format.
5. The user can select one or more packages to update using the checkbox present on the table. After selecting they can update the selected packages.
6. The user will not be able to switch tabs once update starts on a tab.

**Work Branch:** [android-0274-v4.1.0-SDKUpdater](https://github.com/DeerajTheepshi/processing-android/commits/android-0274-v4.1.0-SDKUpdater)

**Related PRs:**

1. [[FEAT] SDK Updater, Individual package updates,ProgressBar](https://github.com/DeerajTheepshi/processing-android/pull/9)

![SDK Updater window on the SDK Tools tab showing packages with checkboxes and available updates](images/deeraj-5.png)

*A) SDK Updater — Tools tab B) SDK Updater — Platforms tab*

## **Milestone 2:**

Users who write different sketches, wallpapers and games would want to test their sketch on various emulator screens. However, we were able to provide them only with a single device emulator(Nexus One). Users had no option to select and run their sketch on different devices. When users wanted to use the emulators created using Android Studio or the Android Command Line tools, they were not able to do so. The users were allowed to run their code only on the default processing_phone emulator. Thus we aimed at providing users with customization of their emulators, allowing users to create/delete/use different emulators. We also had to implement the emulator installer which we decoupled from the SDK Installer.

Another feature addition that we made in this milestone was to enable users to use multiple Emulators at the same time. This was achieved by providing different ports to different Emulators and managing them via a map. It is important to notice that this is still under testing phase.

**Challenges faced include**,

1. The tasks we proposed to do in this milestone were completely new to processing. While providing customization was our primary focus, we had to keep in mind that processing is developed for beginners who have little knowledge about the Android ecosystem. So we had to adopt a beginner friendly UX flow. To ensure this, we decided to provide users with a default emulator, a default system image installer etc.
2. Two new classes had to be written. This was not tough, but I tried to ensure that there weren’t any dependency issues and tried to maintain a constructor based dependency injection whenever possible.
3. The Mac Os UX issues: It was very surprising to us, when we encountered several issues on the UX, only on Mac. The issue also seemed to happen only on certain Mac systems which made the bug even more difficult to debug. Initial fix involved adopting dynamic window size rather than fixing a standard size. Even though this solved certain issues, we could still not solve a particular issue related to the back button. On further research by Cristian, we tried to adopt repaint() and revalidation() of the frames.

The basic UX flow we designed for this section is as follows:

**Part 1: ‘Run on Emulator’ for the first time:**

1. When user hits run on emulator for the first time, the PDE checks for the existence of Emulator in the specified SDK path. If not found, it prompts the user to install a Emulator along with a System Image. PDE ensure that the System Image corresponding to the highest platform level is downloaded. In any case the user wishes to cancel this step, the build will stop and the sketch can’t be run.
2. Finally, PDE prompts the user to install the default processing_phone emulator which is followed by the PDE creating a default emulator and running the sketch on the same.

**Part 2: Emulator Manager:**

1. User selects Android>Emulator Manager.
2. The user is presented with a window which allows them to choose their running platform (Target SDK) (Strictly above 26 is displayed).
3. A table containing all the emulators is displayed. The user can select any emulator in the table to delete it, or to run a sketch on it.
4. The users can also create a new emulator of their choice using the Create button.
5. Creating an emulator consists of 2 steps: device selection and confirmation.
6. Device selection requires the user to select the device that they wish to run their sketch on. It is then followed by a confirmation screen where confirming will create the emulator. After completion the user is taken back to emulator manager screen.

![Emulator Manager window with platform selector, AVD table, and Create, Delete, and Run buttons](images/deeraj-6.png)

![Create AVD wizard screen to select Phone or Wear device type and choose a device](images/deeraj-7.png)

![Create AVD confirmation screen displaying the selected AVD name, device, and system image](images/deeraj-8.png)

*A) Emulator Manager B) Create Emulator C)Confirm Emulator*

**Part 3: ‘Android > Device’ Menu item:**

1. This is the menu item that users can use to select the device/emulator on which they want their sketch to run.

**Work branch:** [GSoC19-p3](https://github.com/DeerajTheepshi/processing-android/tree/GSoC19-p3)

**Related PRs:**

1. [[FEAT]Emulator Creator, Emulator Configuration, Emulator flo](https://github.com/DeerajTheepshi/processing-android/pull/25)w

## **Current State of the project**

There are a list of tasks that the project needs, to ensure that it provides the users with the best experience on all 3 target platforms. These include,

1. Proper information/error message should be displayed to the users. There are certain messages which are to be modified to make the user experience better. For instance, the welcome message isn’t modified to reflect the newly introduced android SDK changes.
2. A default emulator is created when it is already present. The user is also prompted regarding the same. This should be reverted. The program should check for default Emulator existence and create a new emulator only if it is not present already.
3. Modify the Emulator and System-Image installation by either including them into a single progress bar or by indicating which step is currently being executed. The latter is preferred.
4. The emulator download code needs some modification. Currently, it is present in the SDKDownloader class. I would propose to move the methods related to Emulator download from SDK Downloader to SysImageDownloader class where both installations are managed via a single progress bar. Perhaps, later the class name could be modified to depict this change. This proposal fulfills the above task also.
5. After all the above changes are done, a complete testing on all three platforms should be done. Any bug found should be recorded and fixed.

With the vast amount of code changes related to the Emulator part, this does require rigorous testing to make it a successful project. Regarding the Installer and Updater they are fully functional and do not require any major change.

Since we had to prioritise and work more towards emulator milestone , we were not able to complete our third milestone . There were also other Mac related issues which were difficult to debug that took our time from milestone 3.

## Discussions and Documentations

Our main discussion channels were Email, Google Docs and Gitter. Here are the links which document all the discussions that me, Cristian, Sarah and Andres had towards this project. The technical report mentioned here, speaks about all the changes code wise and how they were implemented.

1. [Final Technical Report](https://docs.google.com/document/d/1cZFF9z-6qkCzReTSx5TGWOLSv70aXSdcBMB_57-YI_g/edit?usp=sharing)
2. [Gitter — Processing Android GSoC19](https://gitter.im/processing-android/GSOC19-android-update)
3. [Evolution Doc](https://docs.google.com/document/d/1u9IXZOORS4hlYoRrjMZgjfqhDgHXKWgBJr7zo2oWckM/edit?usp=sharing)
4. [Spec Doc](https://docs.google.com/document/d/1U2xZHCvLO7YeiWTXDE4rCZClWvg4PHYeQuIzgxP_0c0/edit)
5. [Emulator Discussion and Reports](https://docs.google.com/document/d/1enWQDOQdTQhJXq8QXedMrL2GpTELboZXxXsbYiAbim0/edit)
6. [Github repo of all our resources](https://github.com/kfrajer/GSoC2019)

## Topics Exposed

Throughout the course of the last three months I had the opportunity to do Java development, troubleshooting, planning and executing tasks ,with continuous discussion on the tasks at hand. My work extended to the following topics:

1. Different input and output streams in Java.
2. Different containers in Java Swing.
3. Android Build Systems.
4. In-depth knowledge of Command Line SDKTools.
5. Android specific Environment variables.
6. XPath queries, and android XML repositories.
7. Emulators and ports.
8. Significance of Figma and effectiveness of UX discussions.
9. Designing a cross platform UX.
10. Git Flow

## Issues

We faced several issues, which are recorded on our github fork [DeerajTheepshi/Issues](https://github.com/DeerajTheepshi/processing-android/issues?utf8=%E2%9C%93&q=is%3Aissue). Most of these issues were based on UX. We had issues where we either had to fix the UX or redesign to better fit our needs. We also had an [issue](https://github.com/DeerajTheepshi/processing-android/issues/27) related to android environment variables, which was solved after a long discussion with the help of Cristian. Initially, we also had issues which involved the xml queries and parsing the android xml repositories. Proper and timely recording and debugging of these issues helped us in closing these issues.

## **Conclusion**

I’m was happy to work and contribute to an open source project that impacts a global community . Waking up every morning to emails and tasks for the current day made my Summer interesting. Though Summer of Code was a work-from home internship, it did feel like I was working in an office every day. The amount of knowledge and experience I gained in the past three months has made my GSoC experience great. Thanks for Google Summer of Code 2019 and Processing Foundation.
