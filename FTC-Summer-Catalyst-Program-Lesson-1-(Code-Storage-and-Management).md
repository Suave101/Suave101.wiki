# Welcome New Programmer!
Are you ready to transform your robotics skills and become a true innovator? We're thrilled to announce the launch of the FTC Summer Catalyst Development Project Program! This isn't just another summer camp; it's a dynamic, hands-on experience designed to accelerate your growth as a robotics programmer and engineer.

Throughout this immersive program, you'll dive deep into real-world robotics challenges, working collaboratively to design, code, and test solutions. Whether you're looking to master advanced autonomous routines, hone your sensor integration techniques, or simply elevate your problem-solving abilities, the Summer Catalyst Development Project Program will provide the tools, mentorship, and environment to help you achieve your goals. Get ready to turn your ideas into functional robotics solutions and set yourself apart!

# The Basics
In this lesson you will learn the basic skills you will need to be able to manage a codebase. The fundamentals covered in this lesson will be:
* GitHub Organization Management
* GitHub Repository Creation
* GitHub Version Management
* GitHub Branching
* GitHub Repository Forking
* Basic Collaborative Development Skills
* Opening Code in Android Studio
* Configuring a Drivetrain for Roadrunner Teleop

# GitHub Repositories
Okay, imagine your awesome project in Google Docs, right? You're writing a report, or a story, or planning something cool with your friends.

You know how in Google Docs, you can see the "Version history"? You can click "File" -> "Version history" -> "See version history," and it shows you all the different versions of your document, who changed what, and when. You can even go back to an older version if someone accidentally deleted something important, right?

GitHub is like Google Docs, but super-duper-powered for computer code!

Here's how to think about it:

Your Google Doc is your "Code File": Instead of writing sentences and paragraphs, in GitHub, you're usually writing lines of code that tell a robot what to do, or what an app should look like.

"Saving" is a "Commit": In Google Docs, you just write, and it saves automatically. On GitHub, when you make a bunch of changes to your code and you're happy with that set of changes, you "save" it, but you call it a "commit." You also write a little message saying what you changed, like "Fixed the robot's arm movement" or "Added new buttons to the app."

"Version History" is "Git History": Just like Google Docs keeps track of every single change, GitHub (using something called "Git") keeps a perfect record of every single commit you and your team make to the code. You can see who committed what, when, and what their message was. If your robot program suddenly stops working, you can go back through the "commit history" and find when it was working and see exactly what changed!

Working on a "Copy" is a "Branch":

Imagine you want to try a totally new idea for your Google Doc report – like rewriting the whole introduction. You don't want to mess up the main report that your friends are still working on.
In Google Docs, you might make a "copy" of the document to work on.
In GitHub, this "copy" is called a "branch." You create a branch, which is like making a separate version of your code project. You can experiment, try out new features, or fix bugs on your branch without affecting the "main" version of the code that everyone else is using.
"Suggesting Edits" is a "Pull Request":

Once you've finished your amazing new introduction on your Google Doc copy, you want to put it into the main report. So you might share your copy and say, "Hey everyone, check out my new intro, should we add it?"
In GitHub, when you're ready to put your branch's changes into the main code, you create a "pull request." This is like asking the team, "Can we pull my changes into the main project?"
Your teammates can then review your code changes, leave comments (just like in Google Docs!), and suggest improvements before they agree to "merge" your changes into the main code.
"Sharing Docs" is "Sharing Repositories": Just like you share a Google Doc with your classmates, GitHub lets you share your "code projects" (repositories) with other programmers. Many projects are "open source," meaning anyone can see their code and even suggest improvements!

So, think of GitHub as the ultimate organized, collaborative, and super-safe way to build big computer programs with a team, just like you build awesome documents with your friends in Google Docs! It just has extra powerful tools because code is a bit more complex than just words on a page.

# GitHub Organizations
Okay, let's go back to our Google Docs example, but this time, imagine you're not just working on one report with a few friends.

Imagine you're part of a whole school club – maybe it's the Robotics Club, or the Coding Club, or the Newspaper Club.

You, personally, have a Google account. That's like your personal GitHub account. You create it, you log in with your username and password, and you can make your own Google Docs there.

Now, the Robotics Club wants to have all its robot programs in one place, easy for all the club members to access and work on. And they want to make sure only club members can see some secret robot designs.

This is where a GitHub Organization comes in!

A GitHub Organization is like a special Google Drive folder that belongs to a whole group or club, not just one person.

Here's why it's super useful for groups like your Robotics Club:

One Big Central Place for Team Projects:

Instead of everyone in the Robotics Club having robot code scattered across their personal GitHub accounts, the "FTC Summer Catalyst Development Project Program" would have its own GitHub Organization.
All the robot projects (the "repositories" or "repos") for the program would live inside this Organization. It's like having one big, organized shared folder for the entire club's work.
Easy Team Management:

The leaders of the program can invite all the participants (you and your teammates) to join the Organization.
They can then easily give different "permissions" (like "Can Edit," "Can View Only") to different people. For example:
Students (like you): Might be able to edit specific robot projects you're assigned to.
Mentors: Might be able to edit all the robot projects and help everyone.
Program Organizers: Would have the most power, able to add new projects, invite new members, or even remove members who leave.
This is much easier than sharing each individual Google Doc (or GitHub repo) one by one with every single person.
Clearer "Ownership":

When a robot program is in the "FTC Summer Catalyst" Organization, everyone knows it's a club project, not just something one student made on their own account. It gives the project a clear "brand" or "team identity."
If a student leaves the club, their personal GitHub account still exists, but they can be easily removed from the Organization, so they no longer have access to the club's private robot code.
Organized Teams within the Club:

Within the main "FTC Summer Catalyst" Organization, you could even create smaller "teams" – like "Robot A Build Team" or "Autonomous Coding Team."
You could give each of these smaller teams specific access to certain projects. So the "Robot A" team might have access to their robot's code, but not necessarily Robot B's code.
So, a GitHub Organization is essentially a dedicated shared workspace on GitHub for a group, team, or even a company. It helps keep all the projects organized, makes it easy to manage who has access to what, and promotes better teamwork on coding projects.

# R&D (Ripoff and Duplicate)
In FTC Robotics, a GitHub fork is a complete, independent copy of an existing GitHub repository that you create under your own GitHub account or your team's GitHub Organization.

Here's why and how it's used:

Starting Point: The FIRST-Tech-Challenge/FtcRobotController repository is the official "starter code" provided by FIRST for FTC robot programming. It contains the basic framework, sample OpModes, and necessary libraries.

Personalized Copy: When you "fork" this official FtcRobotController repository, GitHub creates an exact copy of it in your personal GitHub space or your team's Organization. This copy becomes your team's version of the robot code.

Independent Development: Once forked, your team can make any changes, additions, or deletions to your forked repository without affecting the original FIRST-Tech-Challenge/FtcRobotController repository. This allows you to customize the code specifically for your robot's design, mechanisms, and competition strategy.

Maintaining Connection: Although your fork is independent, it retains a connection to the original repository it was forked from. This connection allows you to:

Pull Updates: If FIRST releases updates to the official SDK (e.g., new features, bug fixes), you can easily pull those changes from the original repository into your forked copy, keeping your team's code up-to-date with the latest official releases.
Propose Changes (Less Common for FTC Teams): In general open-source development, if you make an improvement to the code in your fork that you think would benefit the original project, you can propose those changes back to the original repository via a "pull request." While this is a core GitHub feature, FTC teams typically only pull updates from the official SDK and don't push their robot-specific code back to the FtcRobotController repository.
In essence, forking provides a structured way to get a baseline set of code, allowing your team to develop independently while still being able to integrate official updates.

***

# Challenge Zone
_**Learn how to use the tools you have learned about in a hands on fashion!**_

## Challenge 0 (Creating a GitHub Repository)
Welcome to your first hands-on challenge! To kick things off, you'll be creating your very own GitHub repository (or "repo" for short). Think of this as setting up the central "home base" for all the code and files for your robotics project. It's where you'll store your work, track every change you make, and eventually collaborate with your team. This step is crucial for organizing your project from day one and getting comfortable with the tools professional developers use every day.

1. Open the [Evium-99 GitHub Organization Page](https://github.com/Evium-99)
2. Find the "New Repository" button shown below and click it:

![image](https://github.com/user-attachments/assets/ca9ac3fc-2d76-4cd9-bddc-794f2b3fec5b)

3. Name the repository
4. Make sure the repository is private
5. Click the "Create Repository" button shown below:

![image](https://github.com/user-attachments/assets/9f97f167-ce2c-4968-b2bf-d08a424fdbf6)

## Challenge 1 (Deleting a Repository)
Great job with your first repo! Now, for our next step, we're going to do something that might seem a little odd: you're going to delete that repository.

"Why delete it?" you might ask! In robotics and software development, it's very common to start a new project by building upon existing code. Instead of starting from scratch every time, we often fork an existing project. For this program, we have a specific starter repository prepared for you that includes all the initial files and setup you'll need. Deleting your practice repo makes way for you to correctly "fork" our official starter code, setting you up for success in the challenges to come!

1. Open the repository
2. Open the settings tab:

![Screenshot 2025-06-22 012047](https://github.com/user-attachments/assets/4b00f8f0-eec8-45aa-9c86-106a745a78ac)

3. Under the General tab, scroll down to the "Danger Zone"

![image](https://github.com/user-attachments/assets/bb98ebf9-6fcd-4dfb-9ca5-08ee147fec30)

4. Select "Delete this repository" and go through the prompts that get you to the following screen:

![image](https://github.com/user-attachments/assets/cce9c12e-a2c6-40c6-883d-0cdb147bb53c)

5. Delete the repository

## Challenge 2 (Forking the Roadrunner Library)

### Why do we use RoadRunner?
We're using a specific **Road Runner library** to fork instead of the standard `FtcRobotController` (the "original" or "official" library) for several key reasons, all focused on making your robot's autonomous mode much more advanced, precise, and consistent:

1.  **Advanced Motion Planning and Control (Trajectories):**
    * The *official* FTC library provides basic motor commands (like `setPower` or `runToPosition`). While you can build autonomous routines with these, they often result in jerky, inconsistent, and less accurate movements.
    * **Road Runner** is a specialized library built for **motion planning and trajectory generation**. Instead of just telling motors to go a certain speed, Road Runner allows you to define complex paths (like smooth curves and splines) and calculates exactly what power and direction each motor needs *at every single point in time* to follow that path. It handles things like:
        * **Velocity and Acceleration Constraints:** Your robot will smoothly speed up, maintain speed, and slow down, preventing sudden jerks.
        * **Consistent Movement:** Because it's precisely calculating everything, your robot will follow the same path more reliably every time.
        * **Holonomic Drives:** Road Runner is particularly good for holonomic drivetrains (like Mecanum wheels) which can move sideways and turn at the same time, enabling very fluid autonomous movements.

2.  **Precise Localization (Odometry):**
    * To follow complex paths accurately, the robot needs to know exactly where it is on the field at all times. This is called **localization**.
    * The official SDK has basic encoder readings, but **Road Runner** is designed to integrate seamlessly with **odometry** (often using "dead wheels"). Dead wheels are separate, unpowered wheels with encoders that specifically measure the robot's movement in X, Y, and rotation, providing highly accurate position tracking. Road Runner uses this data to constantly correct the robot's position and stay on its planned trajectory.

3.  **Tuning Utilities:**
    * Getting a robot to move perfectly with precise control requires a lot of calibration. Road Runner comes with a set of **built-in tuning OpModes**. These help you accurately determine your robot's unique physical characteristics (like how fast its motors really spin, or how much friction it has), which are then used by Road Runner's calculations for precise movements. This makes the setup process much more systematic and effective.

4.  **Community Support and Best Practices:**
    * Road Runner is widely adopted and well-supported by the FTC community. There are many tutorials, Discord servers, and experienced teams who use it, making it easier to find help and learn from others.
    * It encourages good programming practices by providing a structured framework for autonomous.

In short, while the official FTC library gives you the basic tools, **Road Runner elevates your autonomous programming from simply moving the robot to expertly guiding it along precise, repeatable, and optimized paths.** It's a critical tool for competitive FTC teams aiming for high-scoring and reliable autonomous routines. By forking a repository that already has Road Runner integrated, you're starting with a powerful foundation rather than having to set it all up from scratch.

### The Challenge Instructions
1. Open the [RoadRunner](https://github.com/acmerobotics/road-runner) repository
2. Select the fork button:

![Screenshot 2025-06-22 013829](https://github.com/user-attachments/assets/57aac54f-d469-4d62-bbd5-a6293f9b6b11)

3. Name the Repository and make sure the owner of the repository is "Evium-99". Also, make sure the box for "Copy the master branch only" is checked:

![image](https://github.com/user-attachments/assets/3049deaf-c660-48b9-a19a-1888175c5fcc)

4. Click the "Create Fork" button

## Challenge 3 (GitHub Desktop and Branching)
### What in the world is GitHub Desktop and Why does it Exist?
Okay, let's go back to our Google Docs comparison, but now imagine your internet is a bit spotty, or you just prefer to work on your computer.

You know how sometimes you download a Google Doc to work on it offline, or maybe you use a program like Microsoft Word on your computer?

**GitHub Desktop is like a friendly, easy-to-use app for your computer that helps you manage your robot's code files.**

Think of it this way:

* **GitHub (the website):** This is the giant online "robot code library" where all your team's amazing robot programs are stored, safe in the cloud.

* **Your Computer's Files:** This is like the folder on your computer where you actually edit the robot's code.

**GitHub Desktop acts like the super helpful "librarian" right on your own computer.**

Here's what it helps you do with big, easy buttons instead of complicated secret codes:

1.  **"Check Out a Book" (Clone a Repository):**
    * You want to work on your robot's driving program. GitHub Desktop lets you easily "check out" that program from the online library (GitHub.com) and put a copy directly into a folder on your computer.

2.  **"See What You Changed" (Changes Tab):**
    * As you're typing and editing your robot's code files on your computer, GitHub Desktop constantly watches. It's like having a little assistant that points out, "Hey, you changed this line! You added this button!" It shows you *exactly* what's different since the last time you saved.

3.  **"Stamp Your Changes" (Commit):**
    * When you're happy with a set of changes (like you made the robot turn left perfectly), GitHub Desktop lets you click a big button to "stamp" those changes. You also write a short note about what you did ("Fixed left turn"). This saves that version of your code on your computer.

4.  **"Return the Book to the Library" (Push):**
    * Once you've stamped your changes on your computer, GitHub Desktop has another button to "return" those updated files to the online GitHub library. This makes sure your teammates can see your awesome new code.

5.  **"Get New Books from the Library" (Pull):**
    * If your teammates have made changes and sent *their* code to the online GitHub library, GitHub Desktop has a button to "pull" those new changes down to your computer, so your copy of the robot program is always up-to-date.

6.  **"Work on a Copy" (Branching):**
    * Remember making a "branch" was like making a copy of your code to experiment on? GitHub Desktop has a clear dropdown menu that lets you easily switch between different branches, so you can work on your new idea without messing up the main robot code.

**So, think of GitHub Desktop as the friendly app that sits on your computer and makes it super easy to talk to GitHub online, keeping all your robot code organized, backed up, and ready for teamwork, all without needing to learn tricky computer commands!**

> Historically, before user-friendly tools like GitHub Desktop existed, interacting with Git (the system GitHub is built on) meant typing out every command line by line into a dark window called the **command prompt (CMD)** or **terminal**. Want to save your changes? `git commit -m "My awesome update"`. Want to send them online? `git push`. This approach required memorizing many specific commands and their options, which could be intimidating and error-prone for new users. GitHub Desktop (and other "Graphical User Interfaces" or GUIs) was created to put easy-to-click buttons and visual displays on top of those complex commands, making Git much more accessible.

### Challenge Instructions
Okay, let's get your new repository from the browser into GitHub Desktop! This is a super common and important step.

Here are the step-by-step instructions:

**Assumption:** You have already created a repository (or forked one) on GitHub.com and have GitHub Desktop installed on your computer.

---

### Step-by-Step: Opening Your Repository in GitHub Desktop

**Part 1: Getting the Repository Link from GitHub.com**
1.  On your GitHub homepage, you should see a list of your repositories on the left side under "Repositories." Click on the name of the repository you want to open.
    * Alternatively, you can click on your profile picture in the top-right corner, then select "Your repositories" from the dropdown, and click on the desired repository name from the list.
2.  **Find the "Code" Button:** Once you are on your repository's page, look for a green button that says **"<> Code"** (or just "Code"). It's usually located above the file list, to the right.
3.  **Click the "Code" Button:** A small dropdown menu will appear.
4.  **Select "Open with GitHub Desktop":** In this dropdown, you'll see a few options like "HTTPS," "SSH," and "GitHub Desktop." Click on **"Open with GitHub Desktop."**

    * *Self-Correction Note:* If you don't see "Open with GitHub Desktop," you might need to click on the "Local" tab first, or simply choose "HTTPS" and then manually paste the link into GitHub Desktop in the next section. But usually, "Open with GitHub Desktop" is there.

**Part 2: Completing the Process in GitHub Desktop**

1.  **Browser Prompt:** Your web browser will likely pop up a message asking, "Open GitHub Desktop?" or "Do you want to allow this page to open GitHub Desktop?"
2.  **Allow/Open:** Click **"Open GitHub Desktop"** or **"Allow"** (or whatever positive confirmation button appears). This tells your browser to launch the GitHub Desktop application.
3.  **GitHub Desktop Opens:** GitHub Desktop will now open. It will typically show a dialog box that says **"Clone a Repository"** or **"Clone [Your Repository Name]?"**
4.  **Choose Local Path:**
    * In this dialog, you'll see a field called **"Local Path"** (or similar). This is where the repository's files will be saved on *your computer*.
    * It will suggest a default location (e.g., `C:\Users\YourName\Documents\GitHub\YourRepoName` on Windows, or `~/Documents/GitHub/YourRepoName` on Mac).
    * **It's highly recommended to keep your FTC robot code in a specific, easy-to-find folder, often dedicated to your team's projects.** You can click the **"Choose..."** button (or "Browse") to select a different folder on your computer if the default isn't what you want.
    * *Important for FTC:* Make sure this folder is where you intend to do your coding for the robot, as this is where Android Studio or your programming IDE will look for the code.
5.  **Click "Clone":** Once you're happy with the Local Path, click the **"Clone"** button.
6. Make sure to select "For my own purposes" when GitHub Desktop asks you "How are you planning to use this fork?":

![image](https://github.com/user-attachments/assets/f6881a33-8848-4afb-b913-e5fadecc034c)

GitHub Desktop will now download all the files from your online repository to the chosen folder on your computer. Once it's finished, you'll see your repository's name on the left sidebar in GitHub Desktop, and you're ready to start coding!

## Challenge 4 (Opening the Repository in Android Studio)
Okay, you've got your FTC project on your computer (from GitHub Desktop, awesome!) and Android Studio installed. Now, let's get that robot code ready for you to edit!

Here are the step-by-step instructions to open your FTC project in Android Studio:

**Prerequisites:**
1.  **Android Studio** is already installed on your computer.
2.  Your **FTC project** (the folder containing the robot code, which you cloned via GitHub Desktop) is already on your computer.

---

### Step-by-Step: Opening Your FTC Project in Android Studio

1.  **Launch Android Studio:**
    * Find the Android Studio icon on your desktop, in your Start menu (Windows), or in your Applications folder (Mac), and click it to open the program.

2.  **Choose "Open" from the Welcome Screen:**
    * When Android Studio first opens, you'll usually see a "Welcome to Android Studio" screen.
    * Look for the option that says **"Open an existing Android Studio project"** or simply **"Open."** Click on this.

    * *If Android Studio already opened a previous project:*
        * Go to the top menu bar.
        * Click on **`File`** > **`Open...`**

3.  **Navigate to Your Project Folder:**
    * A file browser window will pop up. This is where you need to find the folder where you cloned your FTC robot code.
    * **Crucially, you need to navigate to the *root folder* of your FTC project.** This is usually the folder that contains files like `build.gradle`, `settings.gradle`, and subfolders like `TeamCode`, `FtcRobotController`, etc.
        * **Common FTC Project Folder Structure:** If you forked and cloned the `FtcRobotController` repository (like the Road Runner quickstart), the folder you need to select is usually the one named `FtcRobotController-master` (or similar, if you renamed it). Inside this folder, you'll see the `TeamCode` folder, the main `build.gradle` file, etc.
        * **Do NOT go into the `TeamCode` folder directly.** Select the parent folder.
    * Click through your folders until you find it. For example, if you used the default GitHub Desktop path, it might be in `Documents` -> `GitHub` -> `FtcRobotController-master` (or whatever your forked repo's name is).

4.  **Select the Project Folder and Click "OK" / "Open":**
    * Once you've highlighted the correct root project folder (the one containing the main `build.gradle` file, not just `TeamCode`), click the **"OK"** or **"Open"** button.

5.  **Wait for Gradle to Sync and Build:**
    * Android Studio will now start importing the project.
    * You'll see messages at the bottom of the Android Studio window (often in a status bar or "Build" tab) indicating that **"Gradle sync is in progress..."** and then "Gradle build finished..."
    * **This step is very important and can take a few minutes, especially the first time.** Gradle is downloading necessary components, configuring your project, and getting everything ready.
    * **Do not try to edit code extensively or build the project before Gradle has finished syncing!**

6.  **Explore Your Project:**
    * Once Gradle has finished, you'll see your project files listed on the left side in the "Project" pane (make sure it's set to "Android" view in the dropdown at the top of that pane).
    * Your team's code will primarily be in the `TeamCode` folder, under `java` -> `org.firstinspires.ftc.teamcode`.

That's it! Your FTC robot project is now open and ready for you to start programming.

## Challenge 5 (Branching Out)
Okay, let's create a new branch in GitHub Desktop\! Think of a branch as making a safe copy of your current code project so you can work on a new feature (like making your robot pick up cones) without messing up the main code that's already working (like your robot's basic driving).

Here's how to do it:

**Assumption:** You have your FTC robotics project already open in GitHub Desktop.

-----

### Step-by-Step: Creating a New Branch in GitHub Desktop

1.  **Open GitHub Desktop:** Make sure the GitHub Desktop application is open on your computer.

2.  **Select Your Repository:**

      * On the left sidebar of GitHub Desktop, ensure that the correct repository for your FTC project is selected. You should see its name highlighted.

3.  **Find the "Current Branch" Dropdown:**

      * Near the top of the GitHub Desktop window, you'll see a button or dropdown menu that shows the name of your **current branch**. It usually says something like `main` or `master` (this is the main, stable version of your code).

      * *Look for something like this:*

![Screenshot 2025-06-22 020205](https://github.com/user-attachments/assets/95a48bec-a1a3-4093-be23-b1e3032af45b)

4.  **Click the "Current Branch" Dropdown:**

      * Click on that button. A small pop-up menu will appear with options related to branches.

5.  **Click "New Branch":**

      * In the pop-up menu, you'll see an option like **"New Branch..."** Click on it.

![Screenshot 2025-06-22 020354](https://github.com/user-attachments/assets/1103d9ba-6998-4423-9205-d36b97d730b8)

6.  **Name Your New Branch: **

      * A small box will appear asking you to **"Name your branch."**
      * **Choose a descriptive name\!** It should explain what you're going to work on in this branch.
          * **Good examples:** `feature/cone-pickup`, `bugfix/left-turn-issue`, `autonomous-path-v2`, `experiment/new-drive-method`
          * **Bad examples:** `stuff`, `fix`, `mybranch`
      * **Tips for branch names:**
          * Use lowercase letters.
          * Use hyphens (`-`) instead of spaces (e.g., `cone-pickup`, not `cone pickup`).
          * Keep it short but clear.

7.  **Choose "From" (Base Branch):**

      * Below the name field, you'll see "Create branch from:" with a dropdown (usually showing `main` or `master`).
      * **For most cases, you want to create your new branch *from* your `main` or `master` branch.** This ensures your new branch starts with all the latest working code.
      * Leave this as `main` or `master` unless you specifically know you need to branch off another feature branch.

8.  **Click "Create Branch":**

      * After naming your branch and confirming the "from" branch, click the **"Create branch"** button.

9.  **You're Now on Your New Branch\!**

      * GitHub Desktop will now automatically switch you to your newly created branch. You'll see the branch name displayed in the "Current Branch" dropdown.
      * Any changes you make to your code files on your computer from this point forward will be recorded on this new branch, keeping your `main` branch safe and untouched\!

Now you can start coding your new feature or bug fix with confidence\!

## Challenge 6 (Cruisin' Through These Docs)

Okay, let's get your robot driving in TeleOp using Road Runner, all while keeping your main code safe on a new branch and making commits like a pro\!

This guide assumes:

  * You have **Android Studio** installed.
  * You have **GitHub Desktop** installed.
  * You have already **forked and cloned** a Road Runner Quickstart repository (like `FtcRobotController-RoadRunner-Quickstart`) to your computer using GitHub Desktop.

-----

### Part 1: Setting Up Your New Branch (in GitHub Desktop)

It's super important to work on a new branch so you don't accidentally break the main, working version of your code. Think of it as making a safe copy to experiment on.

1.  **Open GitHub Desktop.**
2.  **Select Your Repository:** On the left sidebar, make sure your Road Runner project (e.g., `FtcRobotController-RoadRunner-Quickstart`) is selected.
3.  **Create a New Branch:**
      * Look near the top middle of GitHub Desktop for the **"Current Branch"** dropdown (it probably says `main` or `master`).
      * Click on it.
      * Select **"New Branch..."**
4.  **Name Your Branch:**
      * In the box that pops up, type a clear, descriptive name for your branch.
          * **Good name examples:** `teleop-mecanum-drive`, `basic-teleop`, `drivetrain-setup`.
          * **Avoid:** `stuff`, `fix`, `branch1`.
      * Make sure "Create branch from:" is set to `main` (or `master`).
      * Click the **"Create branch"** button.
5.  **You're Now On Your New Branch\!** The "Current Branch" dropdown will now show your new branch's name. Any changes you make will only affect *this branch*.

-----

### Part 2: Configure Your Hardware in the Robot Controller App (On your Robot\!)

This step tells your robot's brain what motors you have and what you named them. **The names must exactly match what you put in Android Studio\!**

1.  **Power On Your Robot:** Connect your Control Hub and Driver Hub/RC Phone.
2.  **Open the Robot Controller App:** (The orange FTC app on your Control Hub or phone).
3.  **Go to `Configure Robot`:**
4.  **Start a new configuration or edit an existing one.**
5.  **Add/Name Your Motors:**
      * Go into "Motors" (or "DcMotor").
      * Add four `DcMotor` entries for your Mecanum (or two for tank) drive motors.
      * **Give them CLEAR, simple names like:** `frontLeft`, `frontRight`, `rearLeft`, `rearRight`. (Or `leftDrive`, `rightDrive` for tank).
      * **Write these names down\!** You'll need them in the next step.
6.  **Add/Name Your IMU:**
      * Go to "Expansion Hub Portal 1" (or whatever your Control Hub is called).
      * Find the "IMU" section and ensure it's enabled and named. The default name is usually `"imu"`, which is what Road Runner expects. Keep it simple if possible.
7.  **Save your Configuration.**

-----

### Part 3: Configure Your Drivetrain Code (in Android Studio)

Now, we'll tell the Road Runner code about your robot's motors and how they're set up.

#### **A. Edit `SampleMecanumDrive.java` (or `SampleTankDrive.java`)**

This file connects the code to your physical motors and IMU.

1.  **Open Android Studio.**

2.  **Navigate to the file:**

      * In the "Project" pane (left side), go to:
        `TeamCode` -\> `src` -\> `main` -\> `java` -\> `org.firstinspires.ftc.teamcode` -\> `drive` -\> **`SampleMecanumDrive.java`**
      * Double-click to open it.

3.  **Match Motor Names:**

      * Scroll down until you see lines that look like this (usually inside the `SampleMecanumDrive` part, like a `constructor`):
        ```java
        // Declare your motors
        frontLeft = hardwareMap.get(DcMotorEx.class, "frontLeft"); // <--- CHANGE THESE NAMES
        rearLeft = hardwareMap.get(DcMotorEx.class, "frontRight"); //    to match your
        rearRight = hardwareMap.get(DcMotorEx.class, "rearLeft");  //    Robot Controller
        frontRight = hardwareMap.get(DcMotorEx.class, "rearRight"); //    config!
        ```
      * **Change the names in quotes (`""`) to EXACTLY match the names you used in the Robot Controller app.**
          * *Example:* If your front-left motor is called `FL_Motor` in the app, change the line to: `frontLeft = hardwareMap.get(DcMotorEx.class, "FL_Motor");`
      * Do this for all four (or two for tank) of your drive motors.

4.  **Set Motor Directions:**

      * Below the motor declarations, you'll see lines like `setDirection()`:
        ```java
        frontLeft.setDirection(DcMotorEx.Direction.REVERSE); // ADJUST AS NEEDED
        rearLeft.setDirection(DcMotorEx.Direction.REVERSE);  // ADJUST AS NEEDED
        rearRight.setDirection(DcMotorEx.Direction.FORWARD); // ADJUST AS NEEDED
        frontRight.setDirection(DcMotorEx.Direction.FORWARD); // ADJUST AS NEEDED
        ```
      * **You'll need to test this on your robot.** For Mecanum, a common starting point is `REVERSE` for both left motors and `FORWARD` for both right motors. If your robot drives backward when you push the joystick forward, flip *all* directions. If it turns wrong, adjust one side.
      * `frontLeft.setZeroPowerBehavior(DcMotorEx.ZeroPowerBehavior.BRAKE);` (It's good practice to keep `BRAKE` so the robot stops firm.)

5.  **Configure the IMU:**

      * Ensure the IMU name matches what you configured in the Robot Controller app (usually `"imu"`):
        ```java
        imu = hardwareMap.get(IMU.class, "imu"); // Make sure "imu" matches your config!
        ```

6.  **COMMIT YOUR CHANGES (GitHub Desktop)\!**

      * Go back to **GitHub Desktop**.
      * You'll see `SampleMecanumDrive.java` (or `SampleTankDrive.java`) listed under the "Changes" tab.
      * In the "Summary" box at the bottom, type a short message like:
        `Feat: Configured drivetrain motor names and directions`
      * (Optional: Add more details in the "Description" box, e.g., "Matched motor names to RC app config. Set left side motors to REVERSE for proper forward motion.")
      * Click the blue **"Commit to [your-branch-name]"** button.

#### **B. Edit `DriveConstants.java`**

This file defines basic robot properties, especially important for the IMU.

1.  **Open `DriveConstants.java`:**

      * In Android Studio, go to:
        `TeamCode` -\> `src` -\> `main` -\> `java` -\> `org.firstinspires.ftc.teamcode` -\> `drive` -\> **`DriveConstants.java`**
      * Double-click to open it.

2.  **Adjust IMU Orientation:**

      * Find these lines:
        ```java
        public static final RevHubOrientationOnRobot.LogoFacingDirection LOGO_FACING_DIR = RevHubOrientationOnRobot.LogoFacingDirection.UP; // ADJUST THIS
        public static final RevHubOrientationOnRobot.UsbFacingDirection USB_FACING_DIR = RevHubOrientationOnRobot.UsbFacingDirection.FORWARD; // ADJUST THIS
        ```
      * **These tell the IMU inside your Control Hub how it's mounted on your robot.**
          * Look at your Control Hub. Which side with the **REV logo** on it is pointing towards the front/back/left/right/up/down of your robot? Change `LOGO_FACING_DIR`.
          * Which side with the **USB ports** on it is pointing towards the front/back/left/right/up/down of your robot? Change `USB_FACING_DIR`.
      * *Example:* If your REV logo faces *up* and the USB ports face the *front* of your robot, the example above is correct. If your USB ports face the *back*, you'd change `UsbFacingDirection.FORWARD` to `UsbFacingDirection.BACK`.
      * **Getting this right is crucial for field-centric driving and accurate turning\!**

3.  **Other Constants (`TICKS_PER_REV`, `WHEEL_RADIUS`, `GEAR_RATIO`, `TRACK_WIDTH`):**

      * For **basic TeleOp driving only**, you don't *strictly* need to measure and set these perfectly right now, but it's good practice to at least put rough estimates. These become critical for autonomous.
      * `TICKS_PER_REV`: Look up your drive motor's encoder counts per revolution (e.g., GoBilda 5202 motors are 537.7).
      * `WHEEL_RADIUS`: Measure your wheel's radius in inches.
      * `GEAR_RATIO`: If your motor directly drives the wheel, this is `1.0`. If you have external gears/sprockets, it's the ratio.
      * `TRACK_WIDTH`: Measure the distance between the center of your left and right drive wheels in inches.
      * **Don't worry about `MAX_VEL`, `kA`, `kV`, `kStatic`, `kP`, `kI`, `kD` for now – these are for advanced autonomous tuning.**

4.  **COMMIT YOUR CHANGES (GitHub Desktop)\!**

      * Go back to **GitHub Desktop**.
      * You'll see `DriveConstants.java` listed under "Changes."
      * In the "Summary" box, type a short message:
        `Config: Set IMU orientation and basic robot dimensions`
      * (Optional: Add more details, e.g., "Updated IMU logo and USB facing directions. Added preliminary wheel radius and track width values.")
      * Click the blue **"Commit to [your-branch-name]"** button.

-----

### Part 4: Create Your TeleOp OpMode

This is the code that reads your gamepad and tells the robot to move.

1.  **Open or Create Your TeleOp OpMode:**

      * In Android Studio, go to the `opmodes` folder:
        `TeamCode` -\> `src` -\> `main` -\> `java` -\> `org.firstinspires.ftc.teamcode` -\> `opmodes` -\> (Your TeleOp file, e.g., `MyTeleOp.java`).
      * If you don't have one, right-click on the `opmodes` folder -\> `New` -\> `Java Class`. Give it a name like `MyTeleOp`. Then copy the basic structure below.

2.  **Add Code to Your TeleOp:**

      * Here's a basic Mecanum TeleOp using Road Runner's `SampleMecanumDrive`:

    <!-- end list -->

    ```java
    package org.firstinspires.ftc.teamcode.opmodes; // Make sure this matches your folder!

    import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode; // Or OpMode if you prefer
    import com.qualcomm.robotcore.eventloop.opmode.TeleOp;
    import org.firstinspires.ftc.teamcode.drive.SampleMecanumDrive; // IMPORT THIS LINE
    import com.acmerobotics.roadrunner.geometry.Pose2d; // IMPORT THIS LINE

    @TeleOp(name="My Road Runner TeleOp", group="Concept") // Name shown on Driver Hub
    public class MyRoadRunnerTeleOp extends LinearOpMode { // Use LinearOpMode for simpler structure

        @Override
        public void runOpMode() throws InterruptedException { // Use runOpMode for LinearOpMode
            // Declare your drivetrain object
            SampleMecanumDrive drive = new SampleMecanumDrive(hardwareMap);

            // You can add telemetry here to see what Road Runner thinks your pose is
            telemetry.addData("Status", "Initialized");
            telemetry.update();

            waitForStart(); // Wait for the "PLAY" button to be pressed

            if (isStopRequested()) return; // Stop if the STOP button is pressed right away

            while (opModeIsActive() && !isStopRequested()) {
                // Get joystick inputs
                // Note: gamepad1.left_stick_y is usually NEGATIVE for FORWARD motion
                double drivePower = -gamepad1.left_stick_y;  // Forward/backward
                double strafePower = gamepad1.left_stick_x; // Sideways (left/right)
                double turnPower = gamepad1.right_stick_x;  // Turning (clockwise/counter-clockwise)

                // Tell Road Runner's drive class to apply power
                drive.setWeightedDrivePower(
                    new Pose2d(drivePower, strafePower, turnPower)
                );

                // IMPORTANT: Update the pose estimator. Even in TeleOp,
                // this keeps Road Runner's internal tracking (like IMU/encoders) up-to-date.
                drive.update();

                // (Optional: Add telemetry to see values on Driver Hub for debugging)
                telemetry.addData("X", drive.getPoseEstimate().getX());
                telemetry.addData("Y", drive.getPoseEstimate().getY());
                telemetry.addData("Heading", Math.toDegrees(drive.getPoseEstimate().getHeading()));
                telemetry.addData("Drive Power", drivePower);
                telemetry.addData("Strafe Power", strafePower);
                telemetry.addData("Turn Power", turnPower);
                telemetry.update();
            }
        }
    }
    ```

3.  **COMMIT YOUR CHANGES (GitHub Desktop)\!**

      * Go back to **GitHub Desktop**.
      * You'll see your new TeleOp file listed under "Changes."
      * In the "Summary" box, type:
        `Feat: Created basic Mecanum TeleOp drive`
      * (Optional: Add description, e.g., "Uses Road Runner's setWeightedDrivePower method for joystick control.")
      * Click the blue **"Commit to [your-branch-name]"** button.

-----

### Part 5: Build, Deploy, and Test\!

1.  **Sync Gradle (Android Studio):** After making code changes, Android Studio usually prompts you to "Sync Now." If not, go to `File` \> `Sync Project with Gradle Files`.
2.  **Build Your Project (Android Studio):** Click the "hammer" icon (Build Project) in the toolbar. Look for "Build successful" in the bottom status bar.
3.  **Deploy to Robot:** Click the green "Play" triangle (Run App) button in Android Studio's toolbar. Make sure your Robot Controller device is selected in the dropdown next to it.
4.  **Run on Driver Hub:**
      * Once the app is installed, go to your Driver Hub.
      * Select your OpMode (e.g., "My Road Runner TeleOp") from the dropdown.
      * Press the "INIT" button.
      * Press the "PLAY" button.
5.  **TEST\!**
      * Push your left joystick forward, does the robot go forward?
      * Push left stick left/right, does it strafe correctly?
      * Push right stick left/right, does it turn correctly?
      * If anything is wrong, go back to **Step 3.A (Motor Directions)**, adjust, **COMMIT**, and redeploy. Keep iterating until it feels right\!

Congratulations\! You've successfully configured your drivetrain for TeleOp using Road Runner, all while following good Git practices on a new branch\!

## Challenge 7
Okay, let's get your changes merged from your special feature branch (like `teleop-mecanum-drive`) into your `main` branch, right there in your web browser on GitHub.com!

The key here is that **your branch must be "published"**, which means all the changes you made and committed on your computer using GitHub Desktop (or the command line) have been successfully sent up to GitHub.com.

---

### Step 1: Ensure Your Branch is Published (Pushed to GitHub.com)

Before you can merge in the browser, your branch needs to exist online.

1.  **Open GitHub Desktop:** Make sure the application is running on your computer.
2.  **Select Your Repository:** On the left sidebar, click on the name of your robot's project (e.g., `FtcRobotController-RoadRunner-Quickstart`).
3.  **Check for "Push origin":** Look at the top-right area of GitHub Desktop.
    * If you see a button that says **"Push origin"** (often with an up-arrow icon), it means you have local commits that haven't been sent online yet. **Click this button now!** Wait for it to say "Fetch origin" or "Current branch is up to date with origin/[your-branch-name]".
    * If it already says "Fetch origin" or indicates your branch is "up to date," then your branch is already published!
> If your page looks like the page below, click the "Publish Branch" button:
>
> ![Screenshot 2025-06-22 021508](https://github.com/user-attachments/assets/e9f99d0c-5f02-48c8-87dd-c51afe2bba05)
>

---

### Step 2: Go to Your Repository on GitHub.com

1.  **Open your web browser** (Chrome, Firefox, Edge, etc.) and go to [https://github.com/](https://github.com/).
2.  **Sign in** if you haven't already.
3.  **Navigate to your specific robot project repository.** You can usually find it on your GitHub homepage under "Repositories" or by searching for its name.

---

### Step 3: Initiate a New Pull Request (PR)

Merging in GitHub's web interface is almost always done through a **Pull Request (PR)**. A PR is a way to propose your changes to be merged into another branch, allowing for review and discussion.

You have two main ways to start a PR:

1.  **The Quick Way (Recommended if you just pushed):**
    * After you just pushed your branch from GitHub Desktop, when you visit your repository's main page on GitHub.com, you'll often see a prominent yellow or green banner at the top. It will say something like:
        "**[your-branch-name]** had recent pushes less than a minute ago. **Compare & pull request**"
    * Click on the **"Compare & pull request"** button in this banner.

2.  **The Manual Way (If the banner isn't there):**
    * Click on the **"Pull requests"** tab near the top of your repository page.
    * Then, click the big green button that says **"New pull request."**
    * On the "Compare changes" page that appears:
        * Make sure the **"base" branch** is set to `main` (or `master`). This is the branch you want your changes to go *into*.
        * Make sure the **"compare" branch** is set to your new branch (e.g., `teleop-mecanum-drive`). This is the branch *with* your changes that you want to bring in.

---

### Step 4: Describe Your Pull Request

Now you're on the "Open a pull request" page. This is where you explain your changes.

1.  **Title:** Give your Pull Request a clear, concise title.
    * *Good Example:* `Feat: Implement Basic TeleOp Drivetrain with Road Runner`
    * *Another Example:* `Fix: Corrected Robot's Left Turn Behavior`
2.  **Description:** In the larger box below, provide more details about what you did, why you did it, and any important notes for teammates.
    * *Example:* "This PR sets up the Mecanum drivetrain motors and IMU in `SampleMecanumDrive.java` and `DriveConstants.java` to allow for basic TeleOp control. It also includes `MyRoadRunnerTeleOp.java` for joystick input mapping. Motor directions have been tested and verified."
3.  **Review Changes:** Before clicking the next button, scroll down. You'll see all the files you changed. Green lines are new code, red lines are deleted code. This is a good chance to double-check your work.

4.  **Click "Create pull request"** (the green button).

---

### Step 5: Merge Your Pull Request

After creating the PR, you'll be on its dedicated page.

1.  **Wait for Checks (Optional but Recommended):** If your project has automated checks (like code linting or tests), GitHub will run them here. You'll see a status like "All checks have passed" or "Some checks failed." Ideally, wait for them to pass, as failed checks often mean there's a problem with your code.

2.  **Look for the "Merge pull request" button:**
    * If there are **no conflicts** (meaning your changes don't crash with changes someone else made to the `main` branch), you'll see a prominent green button that says **"Merge pull request"**.
    * **If there ARE conflicts:** This button will be grayed out, and GitHub will clearly tell you there are "Conflicts that need to be resolved." You usually cannot merge directly in the browser with complex conflicts. You'd typically go back to GitHub Desktop, "pull" the `main` branch into your feature branch to resolve the conflicts there, commit, and then push again.

3.  **Click "Merge pull request".**
4.  **Confirm Merge:** A small pop-up window will appear. You can add a brief merge message if you want, or just use the default.
    * Click the green **"Confirm merge"** button.

---

### Step 6: Delete Your Branch (Clean Up!)

Once merged, your changes are now part of the `main` branch. Your feature branch is no longer needed.

1.  **Click "Delete branch":** Immediately after a successful merge, GitHub will often show a button (or text link) that says **"Delete branch"** (e.g., "Delete branch `teleop-mecanum-drive`").
2.  **Click this button.** This tidies up your repository by removing the old feature branch from GitHub.com. (It still exists on your computer until you clean it up in GitHub Desktop later, but that's a different step).

Congratulations! Your code is now safely integrated into your `main` branch, and anyone on your team can now pull the `main` branch to get your latest updates!

***

# Excellent work! Give yourself a huge pat on the back!

You've just tackled some of the most fundamental and powerful tools in modern software development, all while diving into the exciting world of robotics. Learning all of this is a significant achievement:

* **GitHub Organization Management:** You understand how teams organize and control their projects.
* **GitHub Repository Creation:** You know how to start a new project's "home base" online.
* **GitHub Version Management:** You've grasped how to save and track every change to your code.
* **GitHub Branching:** You can now safely experiment and work on new features without breaking the main project.
* **GitHub Repository Forking:** You know how to make your own copy of an existing project to build upon, like with Road Runner!
* **Basic Collaborative Development Skills:** You're starting to learn how programmers work together on the same project using branches and merges.
* **Opening Code in Android Studio:** You're comfortable getting your robot's code ready for editing.
* **Configuring a Drivetrain for Road Runner TeleOp:** You've taken the first big step into advanced robot motion, getting your robot moving precisely with powerful tools.

You've built a fantastic foundation for your robotics journey. Keep up the amazing work!