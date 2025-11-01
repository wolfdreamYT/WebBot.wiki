### Welcome to Official Server setup - Normal Version

***

## Step 1: Install Requirements

* install Python 3.8+ (3.11/3.13 is recommended)
* install pip (Python package manager)
* Requirements.txt

Run `pip install -r requirements.txt` to install libraries required
If terminal says you cannot import or any errors occur, look in `server.py` to find the imports section at the top and add all the names into `requirements.txt` (excluding the import part, only the names like bs4, time, os, etc).

***

## Step 2 - Configure Auth System

1. go to `server.py` in the root files
2. Scroll to around page `27` to find the Auth Credentials
3. Edit those to your liking (only edit the text inside the double quotes, nothing else)

## Step 3 - Start Your Server

1. Enter CMD Prompt/Terminal and run `cd /directory/to/webbot/folder/`
2. Then, run `python server.py`

And boom! Your server should start locally on your network allowing you and your family/friends to use it. Your friends can only use it when connected to your exact wifi network, so please keep this in mind, it is only on your LAN.