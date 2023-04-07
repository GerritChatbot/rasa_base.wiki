# Table of contents

1. [HOW TO GET GERRIT TO YOUR PERSONAL PC](#getting_gerrit)
   - [Get Python](#get_python)
   - [Download project](#download_project)
   - [Create & Activate virtual environment](#virtual_environment)
   - [Get requirements](#requirements)
   - [Run chatbot](#run_chatbot)
   - [Final instructions](#final_instructions)
1. [HOW TO USE GITHUB](#how_to_github)
   - [Feeling safe in your branch](#branch)
1. [HOW TO NAVIGATE INSIDE THE PROJECT](#navigate_in_project)
   - [YAML files](#yaml_files)
   - [domain.yml](#domain.yml)
   - [nlu.yml](#nlu.yml)
   - [rules.yml](#rules.yml)


# HOW TO GET GERRIT TO YOUR PERSONAL PC <a id='getting_gerrit'></a>
## Get Python 🐍 <a id='get_python'></a>
The version of Python you want is **3.8.10**

Please follow [this general tutorial](https://www.tutorialspoint.com/how-to-install-python-in-windows) on how to install Python to your PC. Do not let their screenshots confuse you though - they are making the example on a different version.

- Link for the specific version of Python (3.8.10) is [here](https://www.python.org/downloads/release/python-3810/) - you have to scroll quite a bit until you get to the list of downloadable files ❗

- If you are unsure whether you are 32 or 64 bit Windows (needed to select the right file to download), you can follow [these instructions](https://helpcenter.trendmicro.com/en-us/article/tmka-14342)


## Download project 💾 <a id='download_project'></a>
You want to download the entire project to your own (we call it "local") machine. When you are in the main repository, you will see selection similar as below:
![image](https://user-images.githubusercontent.com/71963709/197876117-c5a22d6d-e26c-43af-bd5c-595d8c1a1cf0.png)
Make sure you are in the **main** branch. Then you click the green button which allows you to download the project as a zip file. Click this option and then unzip the downloaded project somewhere easily accessible.

## Create & Activate virtual environment 💬 <a id='virtual_environment'></a>
Now that you have both Python and the project available, you want to make something called "virtual environment". 

Do no worry too much about what this step means - it is a tool for managing code - a tool we need to use.

Go into your new project folder. Click inside the path explorer (mine below) and type `cmd`.
![image](https://user-images.githubusercontent.com/71963709/197878252-ef6415eb-3afe-4416-b8a4-01fd996f0ba5.png)

It will launch something called command line or terminal - a black box. Now you have to type `python -m venv venv` to it and press enter - if everything works you should have a new folder called "venv" inside your project folder.

Now we have to turn the environment on. 

- **Windows**: You do that by typing `venv\Scripts\activate` to your terminal and pressing enter
- **Mac OS**: You do that by typing `source venv/bin/activate` to your terminal and pressing enter

On the left side of the terminal the name of the virtual environment (venv) should appear in paranthesis - if it does, you know you are done.

## Get requirements 📝 <a id='requirements'></a>
With venv being active we can make sure you have all the necessary components in your computer.

This step is extra easy! Just type `pip install -r requirements.txt` into your terminal.  It might take a while, please be patient.

## Run chatbot 🥳 <a id='run_chatbot'></a>
You should be able to interact with our chatbot by typing `rasa shell`. It will take a moment to load but then you can interact with it by typing some text. When you are done you can stop it by typing `\stop`

## Final instructions 🧠 <a id='final_instructions'></a>
The next time you will want to interact with our chatbot, you can do it just by activating your venv (using `venv\Scripts\activate`) and then running the chatbot. You do NOT have to download the requirements again.

However if you want to use the most recent version of chatbot, you will have to download the zipped project again and replace the old files by new ones (by dragging them to your dedicated folder).

# HOW TO USE GITHUB <a id='how_to_github'></a>
## Feeling safe in your branch :heart_decoration: <a id='branch'></a>

When you want to make any change in this project, always think of doing these changes in your own branch - your own copy of the existing version.

As soon as you decide to change anything within this project, GitHub will ask you whether you want to make these changes directly into the main branch (which is called "main") or if you want to make a new branch. When faced with this decision it is almost always better to make these changes in a new seperate branch. That way if you ever make a mistake it will only be a mistake in your own personal branch where it might be easier to fix.

Using this approach, each branch is just a copy of the main branch with some additional changes. Each time you make changes you do something will call a "commit". A commit is some confirmed change which you made inside a branch. One branch can have many different commits each making changes to different files. However all these changes should somehow be related. 

For example imagine you have two different tasks: 
- for some reason we want to have photos of each member of our team on github
- you promised to work on an intent called `amazingly_cool_intent`

In such a scenario it would be great if these two tasks were seperated - each would have its own branch. These branches are both copies of the original main branch, and so each will have its own different commits (changes). Perhaps `photo_branch` will have changes in form of some .jpg documents being added while `my_new_intent` branch will have some changes of .yaml files. 

If you were working on many different unrelated tasks in one branch it would be extremely difficult to navigate yourself in all those changes!

Doing seperate tasks in seperate branches makes sure that everyone knows where his/her current work is located and that other people do now intefere with it. Once you are done with your changes you just "request" for your changes to be "merged" (incorporated) into the main branch - because in the end all the changes should end up there! This request is called a "pull request" and usually someone more experienced will confirm that there are no conflicts with any other possible changes that may have been added to the main branch in the meantime (perhaps someone already merged his own branch with only one photo while you have all of them!).

Video demonstration of how to do these steps:
- [making a change in a file](https://youtu.be/WSWnch-SyPM?t=135)
- [commit change to a new branch](https://youtu.be/WSWnch-SyPM?t=235)
- [switch to new branch](https://youtu.be/WSWnch-SyPM?t=290)
- [making a pull request for merge](https://youtu.be/WSWnch-SyPM?t=467)

:boom: Please note that the GitHub from video might not always look exactly the same, however is good enough (for example master branch is what we call main etc.)
