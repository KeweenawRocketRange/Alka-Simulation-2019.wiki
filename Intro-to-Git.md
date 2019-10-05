# Intro to Git
## Why do we use Git?
Git provides us with the following useful characteristics that make it more useful than storing it locally or on other cloud services.
### Backups
Our Git repositories are regularly backed up by GitHub to reduce the risk of data loss
### Source Control
Git enables us to review code before it is merged into the production repositories. This helps reduce mistakes to assure that future Simulation team members look at the best, correct code and so that we all have the same source file.
### Consolidation
Having all of our code in one place makes things easier to find.
## When should you use Git?
Anytime you are working on code for the Simulation team, you should be using Git to back up your files. This mitigates loss on the off chance your computer explodes or breaks down, and also to use for future reference and for the clubs feature
## Where should my local Git files go?
This is up to you! But, personally these are what I (Zach Noel) do in maintaining my Git files.
### Recommended location for your Git files
I recommend that you keep your Git files in a directory that is easy to navigate to via command prompt. This is because you will be using command prompt often to push, commit, etc all of your code.
It is easier to navigate on cmd to this directory...

    C:\tmp\Git\Personal

Then it is to this one...

    C:\Users\zjnoel\Documents\Git\Personal

### Production and Development Repositories
Please keep separate directories for your personal copy of the repo, and the production repo. It is very easy to accidentally push code to the production repo.

## Git Documentation
Please see [this link](https://help.github.com/en/articles/set-up-git) for help on learning the basics of Git. I will provide a layman's guide in a new page, but this tutorial provided by GitHub is pretty intuitive.

There is install documentation for installing Git on Windows Machines. This NEEDS to be installed in order for you to be able to easily commit and push changes to the repo here.

***

# Git: Walking through an example
The best way to learn is to learn through an example. This narrative will provide you with **ALL** of the tools you need to bring code locally from your computer to the Simulation repo.

## Step 1: Test that git was installed correctly.
Did you install Git correctly as per the documentation? Let's try it!
Open up Command Prompt, and try running the command `git`.
You should see something like this.
![Running the command git should pop this menu up if you installed it correctly.](https://i.imgur.com/QM62DjX.png)
If you did not install it correctly, it will not recognize that command, and you will need to uninstall and reinstall Git. Make sure you follow the install documentation precisely, or this documentation will be of no use to you.

## Step 2: Forking the repository
When we want to make changes to **the master branch** of our code (I.E. the master copy of the code that everyone can see), we do not want to immediately make the changes to the "good" code. After all, you may think that your code is correct, but someone else may have a second opinion. For these reasons, we want our code to have a **review process**. To get started on this, we need to **fork** the repository and create your own personal copy of the repository. How do you do that?

Well, it actually is not too complicated. Navigate to the Simulation repository, and you should see a fork button that looks like this...

![The fork button](https://i.imgur.com/GAbr4oY.png)

Go ahead and click that, and follow the instruction it presents you with. If done correctly, you should now have a copy of the master branch in your own personal repository. Take a look:

![](https://i.imgur.com/fEcYx3M.png)

## Step 3: Do you know how command prompt works?

Next, using **command prompt**, navigate to the directory that you want to store the files in. Make note of the possible useful commands below.
* `cd` , which stands for **"change directory"** is the command that allows you to change the directory of the path that you want to move to.
* `cd ..\` will move back in the directory **by one level** (E.G. if you are on `C:\Windows\Program Files x86` and use cd ..\, it will go to `C:\Windows`
* `cd \` will move **ALL** the way back in the directory. (E.G. if you were on `C:\Windows\Program Files`, it would go to C:\
* `cd` with conjunction of a filepath will allow you to move further into the filepath. For example, if you were in `C:\` and wanted to move to Program Files, you can do `cd Windows\Program Files`
* If you want to move to another drive, you can type in the name of the drive directly into command prompt to change the drive. For example, to move to the D drive you would only need to type in `D:`
* You can use the tab key to auto complete file paths, or continue auto-completing paths that are within the current directory that you're in. If you began to type in "Progr" and hit tab, it would autocomplete with Program Files if there was a filepath that matches that name.
***


## Step 4: git clone

To copy the personal repository to your computer, you will need to make the use of another git command, which is `git copy X`, where X is an argument for the URL of the personal repo that you are copying to. Let's give it a shot.

To grab the URL of the repository to clone it, click on the "clone or download" button on your personal repository, then copy the URL that is given:

![](https://i.imgur.com/JdJQZVB.png)

At this point, you should now be on the correct directory on command prompt. Run the following command...

`git clone [URL]` and then hit enter, and it will copy the repository to that folder. I have run some of the command prompt commands below as an example.

![I navigated back to C:\, then navigated to tmp as my choice for copying the repository.](https://i.imgur.com/hFYbprR.png)

We can check and see if it copied correctly by navigating to that directory on the Windows explorer.

![Looks like it worked.](https://i.imgur.com/2NBlFEb.png)

Any files that are modified within that folder will be potentially added to the repo. Now you can start working on your code modifications etc.

## Step 5 committing and pushing changes to the personal repository

Step 5 begins after you have made changes to the code that you want reflected in the personal repository (and eventually the master branch of the public repository). Let's assume you've made changes and you're ready to show off your changes.


***
### **NOTE: When you do `git clone` , you will not start off inside of the Alka-Simulation folder!! You need to `cd Alka`, hit tab, and then hit enter so that you step one more folder deep into the actual folder.**
***

To get the changes reflected online on the repository, perform these actions **in order!!!!**
1. `git add *` - Using this command will add all of the files within the git directory that is on your computer.
2. `git commit -a -m "MESSAGE GOES HERE"` - make sure all of your commits list what you've changed.
3. `git push` - git push will push all of the changes to the repository online.

You should now have any changes reflected on the repository. If you have finished all of your changes, you can now begin a pull request.

## Step 6: Pull Requests, and Code Review

Once you believe you are ready to merge the changes to the public repository, you will want to 




## [UNDER CONSTRUCTION]