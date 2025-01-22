# Step 4 - Clone a Repo

Open up a terminal on your Windows or Mac.

Key Concepts
- Know how to open up your Terminal quickly.
- Keep your Terminal in your Mac Dock or Windows Taskbar for quick access.
- terminal, command line, command line shell, etc. all refer to the same thing - a computers text-based non-gui user interface.
- A common operation using git is to "clone" an existing repository. Using "git clone" is like copying the repo from GitHub to your Windows or Mac.

## Clone the Module 1 Repo

Use this command in the terminal.  Either type it in (preferred until you get comfortable with the command line) or copy/paste it.

```
git clone https://github.com/axbjos/inet4031-module1-introduction.git
```

This will work identically on a Mac or Windows PC.  In the screen shots below Mac screenshots are shown.

<img width="1020" alt="Screenshot 2024-11-20 at 3 32 14 PM" src="https://github.com/user-attachments/assets/e4c1758f-8470-461c-bab8-08ae28705a75">

### LAB 1 - STEP 4 - SUBMISSION ITEM #3

Take a screenshot similar to what you see in the picture above that shows the successful clone of the repo, and add it to the submission document. 

## Where Am I?

So far we've installed Git and used it to clone one of the instructors repos.  Cloning copies a repo from GitHub to your laptop...so where is it?  

Type in the following (Windows or Mac) - it means show the (p)resent (w)orking (d)irectory pwd
 
```
pwd
```

Mac

<img width="1061" alt="Screenshot 2024-11-20 at 3 35 44 PM" src="https://github.com/user-attachments/assets/1302b1f4-af94-45c9-8cc0-625a34c18d50">

Windows

![pwdcommand](https://github.com/user-attachments/assets/66401a4f-ba27-4872-acde-17aae3b85f9f)


Notice that while there are difference, the response to the command on Mac and Windows is very similar.

The output of the "pwd" command prints out what your "present working directory" is.

On the Mac it is (remember your specific info will be different - unless you too are jaxberg:

**Mac**
/Users/jaxberg

**Windows**

C:\Users\jaxberg

Mac and Windows command lines use slightly different syntax.  Notice the difference in direction of the **slashes** the forward slash: / and the backslash \.

The slashes indicate where in the filesystem of the computer you are in.  Remember that one of the responsibilities of a computer system is to manage the storage of files.

## Home Directories

You are probably familiar with the term "Folder."  Folder are groupings of files on your computer.

Folders:

<img width="907" alt="Screenshot 2024-11-20 at 3 43 27 PM" src="https://github.com/user-attachments/assets/29e23990-b156-4caf-9c42-91e10d671a00">

You've no doubt used the "Finder" on your Mac or the "File Explorer" on your Windows PC to find a file or save a file or whatever.

We can view the same information on the command line.  For example, in the above screenshot we see a bunch of folders.  There are all in MY user's folder on this Mac.

Here is the same view on the command line:

<img width="919" alt="Screenshot 2024-11-20 at 3 46 41 PM" src="https://github.com/user-attachments/assets/f4065194-f574-4072-990f-86a7121f80e8">

Notice that you see the same stuff in both pics.  In the GUI we see the Applications folder, Movies, Music, Downloads, etc.

In the command line we see the same thing: Applications folder, Movies, Music, Downloads, etc.

The GUI and Command Line are two views to the same stuff.

We do use different terminology though...

- GUI - groupings of files are called "Folders"

- Command Line - groupings of files are called "Directories"


### LAB 1 - STEP 4 - SUBMISSION ITEM #4

Use the File Explorer (Windows) or the Finder (Mac) to locate your "home" folder.  Take a screenshot.  Do you see the Folder/Directory of the Repository you cloned using git?  You should.  On your machine duplicate what I am doing in the following example.  

Add two screenshots to your document:

- Screenshot of the GUI where we see the inet4031-module1-introduction Git repo.
- Screenshot of the Command Line showing the inet4031-module1-introduction Git repo.

**Examples**

Windows

![fileexplorer](https://github.com/user-attachments/assets/2291e0a3-978b-424d-835f-97b536eba4ea)


Use the command line command "dir" or "ls" in Powershell to get a listing of the directory.

![directorylist](https://github.com/user-attachments/assets/62db77bb-f23c-40e4-ba5c-9a5af05ad207)


Mac

<img width="921" alt="Screenshot 2024-11-20 at 4 07 26 PM" src="https://github.com/user-attachments/assets/a2b03eb2-51ea-41fb-9ab3-39e85cebfb21">

Use the command line command "ls" in the Mac terminal to get a listing of the directory.

<img width="914" alt="Screenshot 2024-11-20 at 4 06 18 PM" src="https://github.com/user-attachments/assets/501d8ea9-f1d5-446a-a4fb-f3a68e4e13ac">


## Finally

Use the command line and GUI to navigate into the cloned GitHub repository using the "cd" command.  This works the same on Mac or Windows.

Key Concepts
- When we clone a GitHub repo a copy of that repo is stored on our Windows or Mac as a folder/directory. This is now our "local" copy of the repo. AKA - the Local Repo
- The repo out on GitHub we cloned from is called the "remote" repo.
- But as we'll see in upcoming Lab work, a local repo has special powers. The Git software we installed knows this directory is a Git repo and will manage our changes for us.

```
cd inet4031-module1-introduction
```

Viewing the files via the command line (Windows dir shown - on the Mac use the command "ls", in Windows Powershell we could've also used ls)

Viewing the repo with the command line.

![intherepo](https://github.com/user-attachments/assets/270dd1bf-3b7b-4cc5-aff7-8c17d23f1a08)

Viewing the repo with the GUI

![guirepofiles](https://github.com/user-attachments/assets/39047e8d-b867-4100-af33-67ce501e9166)

Since we cloned the repo from GitHub, it should have the same files:

![repofiles](https://github.com/user-attachments/assets/c3cc5f8a-600b-4fef-ab94-121670103248)

















