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
