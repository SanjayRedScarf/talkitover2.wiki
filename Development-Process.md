# Work Process

This guide will explain how you should proceed with starting a new feature/implementing something in the talk it over bot.

## Step 1 - Readme

If you haven&#39;t already, follow the steps on the Readme.md file in the following GitHub repository to get the bot working on your local machine:

[https://github.com/SanjayRedScarf/talkitover2](https://github.com/SanjayRedScarf/talkitover2)

## Step 2 – Setup

(If you have just completed step 1 and it is your first time working on the bot, then skip to Step x).

Before beginning work on a new feature, you must first make sure you have the latest code from the GitHub repo on your local machine. To do this, simply open a command prompt and navigate to the root of the project&#39;s directory on your local machine.

Once there, if you are using Git Flow for the first time, follow the commands in the below screenshot (commands explained below the screenshot):

![](RackMultipart20210124-4-1m845vp_html_aa830adc2d4c94e2.png)

Firstly, you need to pull down the main two branches to your machine (&#39;master&#39; and &#39;SanjayRedScarf-new&#39;). You should already have both, but the first two commands are just to make sure you have both.

The &#39;git status&#39; command checks which branch you are on and if there are any changes pending a commit on that branch. Make sure when running this command that you are on the &#39;SanjayRedScarf-new&#39; branch.

Next, run the &#39;git pull&#39; command to make sure you have the latest changes of the branch on your machine.

Once the above initial checks complete, you can now initialise Git Flow in your local repository by running the &#39;git flow init -f&#39; command. Follow the rest of the steps in the screenshot above to get this setup.

Once setup, the final command to run is &#39;git flow feature start {Your Branch Name Here}&#39;. This will create a new branch based on the current branch that you are on for you to work on.

**If you have already initialised Git Flow in your repo, then you can skip the above steps and just do a git pull on the &#39;SanjayRedScarf-new&#39; branch and then follow the last command.**

## Step 3 – Merge and Push

Once you have completed work on your branch, you are now ready to merge this branch with develop.

Firstly, follow relevant steps above to get the latest changes on the &#39;SanjayRedScarf-new&#39; branch onto your local machine.

Next, checkout your branch, and run the following command:

![](RackMultipart20210124-4-1m845vp_html_88d6a26fec002ced.png)

The above command will merge any changes that are on the &#39;SanjayRedScarf-new&#39; branch that may have been made after you branched off it (which won&#39;t be in your branch) into your branch, giving you the latest changes that other people have made as well as the changes you have made.

**If you encounter merge conflicts, then these will need to be fixed – you can speak to another developer about fixing these if you require assistance.**

Once the changes have been merged, you can proceed to push the branch up to the GitHub repository using the following commands:

![](RackMultipart20210124-4-1m845vp_html_5edbbff70d982065.png)

**Make sure that the commit message says something useful about the changes you have made so that other people know what has been changed.**

When running the final command, it may prompt you to run an extended command of &#39;git push&#39;. This is because the branch may not yet exist in the GitHub repository, therefore, you would have to create it – **command prompt should display the command you need to run so just copy, paste and run it.**

## Step 4 – Pull Request

Once your branch is in GitHub with the changes you have made, you will need to create a pull request to merge it back into the &#39;SanjayRedScarf-new&#39; branch. This is done within GitHub. To do this, do the following:

1. Create a new pull request by clicking the &#39;New pull request&#39; button above the listed files (see screenshot below):

![](RackMultipart20210124-4-1m845vp_html_d0238888b00fd824.png)

Once clicked, you should see a page like the below:

![](RackMultipart20210124-4-1m845vp_html_20240afaa7cd8333.png)

1. On this page, there is a left arrow in between two dropdowns – **make sure that your branch is on the right hand side and the &#39;SanjayRedScarf-new&#39; branch is on the left.**
2. Once ready, click the &#39;Create pull request&#39; button.
3. At this point, someone else will perform a code review (check the code for errors/make sure the code is correctly done as of the requirement(s)) and then complete the pull request once they are happy or go back to the creator of the pull request with some suggested changes/corrections.
4. If there are changes to be made after a pull request, simply abandon the original pull request  make the changes locally  push up the changes and then create a new pull request.

## Adding Triggers and Responses

In the talkitover\_app.py file, to add triggers and responses, do the following:

1. Add already used variable twice, once above and once in function
2. Add array of synonyms, stick to order in spreadsheet
3. Globablize already used variable
4. Add msg says variable
5. checkusermessage() on array of synonyms, or specifc instructions based on spread sheet
6. Add selectrandomresponse() if statement based on priority in spread sheet