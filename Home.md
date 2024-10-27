# Guide to Roblox utility codes (Python | .py files)

All codes are highly recommended to be used on [Visual Studio Code (VSC)](https://code.visualstudio.com/).

You are recommended to:
* Make a Folder and open it in Visual Studio Code.

![image](https://github.com/user-attachments/assets/a00c7c88-b41c-4828-b74d-5e0bf20379d8)


* Make a new file within VSC platform and make a `.py` extension while naming it. Example: `group-checker.py`

![image](https://github.com/user-attachments/assets/e4bc9108-131c-4c63-b201-5450d643e9af)



### Required libraries
You must run this within the Visual Studio Code terminal if you haven't used such codes before. This installs the `requests` library from Python. This is needed to launch API requests to Discord and Roblox.

```pip install requests```



## [User info (Basic)](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/user_info.py)
This code utilizes a Discord webhook to send a neat embed in a Discord channel containing Roblox user information. We have selected a Discord output because it is easier to read the bio of the accounts and also view the avatar of banned users. 
### How to make a Discord Webhook?
 
![image](https://github.com/user-attachments/assets/3cdc0352-a82a-4d9e-976b-79ebb7bcff11)

Go to a server you own (private server recommended), click the drop down and select **Server Settings**.

![image](https://github.com/user-attachments/assets/221688d1-c93f-4fb5-964f-41f9ebb19dab)

Select **Integrations**, and create a new **Webhook**.

![image](https://github.com/user-attachments/assets/1ef3821e-813b-4c1b-952c-59f146042ab8)

Copy the Webhook URL and paste it in the **"WEBHOOK_URL" value of the code within the `" "`**.

![image](https://github.com/user-attachments/assets/6b815400-80fe-40fe-b744-1202f4c7f2ae)


### Code Functioning

The code should now work. Copy paste it in Visual Studio Code (VSC), and click on **Run Python file.**

![image](https://github.com/user-attachments/assets/0e0bccee-848c-40ed-b678-96ec0ff3e595)

**Enter a Roblox Username/ID in the Terminal. Can also be a terminated user.**

![image](https://github.com/user-attachments/assets/9b5013e4-4ce7-4645-8ff7-bdbee25e9d6e)

Once you press enter, the process may take some seconds to a few minutes. If the output is successful, check your Discord channel linked to the Webhook.

![image](https://github.com/user-attachments/assets/1aa314e7-77a9-4db3-af9f-0c51e5ddabf9)

![image](https://github.com/user-attachments/assets/7113f846-5e86-444d-a2bf-cdd3cbebaffa)


### Possible errors
* Incorrect Usernames/IDs - Double check the entered username.
* No embed sent on Discord - Double check your Webhook link, Discord API status. If the issue persists, it's likely because the profile's about me section has a lot of characters for Discord to print.
* Error code 400 - Possible due to API outages. Try after some time.

## [User info (Extended)](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/user_info_extended.py)
This code is generally used to check if the user is linked to any suspicious accounts which may hint to illegal/inappropriate behavior behind the scenes.
Similar to the previous code, [you'll need to make a Discord Webhook](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/wiki#how-to-make-a-discord-webhook).

### Code Functioning
This code returns lists of:
1. User's Roblox Friends
2. User's Terminated Followers
3. User's Terminated Followings
4. User's Terminated Friends

The use? Seeing the usernames of terminated people linked to the profile go a long way in helping detect inappropriate accounts.

**It is completely normal for the code to take some time to complete execution. Bigger the numbers, longer the time takes.**

**Run the Python code, as the previous one.**

Typically, you will get an embed within the Discord channel.

![image](https://github.com/user-attachments/assets/3581f8ed-6774-4fe6-bddc-cf001bcf7e5a)

**Note that the Terminated Followers and Terminated Followings may not be accurate for a high number. This is due to Python's slow processing speed and API request time limit.**

If the embed is too big to send, i.e, exceeds the Discord character limit of 2,000 characters, you are given an option to make a text file.

![image](https://github.com/user-attachments/assets/71fff788-5be8-477e-8c1a-27ee92215eb2)

You should see a text file (.txt) appear in your folder. Open it.

![image](https://github.com/user-attachments/assets/2445a38d-74fe-4578-8ff7-5f1bf2ea5e76)

To save your storage space, you can save this text into pastebin or log it somewhere in Discord.

## [User-in-group Check](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/user-in-group-checker.py)
This code checks if the Roblox user is in the group or not. If they are, the code returns true and also the rank of the user in the group. If not, it returns a false.

Run the Python code and input the username, Roblox Group ID in the terminal.

![image](https://github.com/user-attachments/assets/dc4eb2dc-ea85-4c6a-9348-f3663d1235d5)

Just in case you don't know, this is part of the Roblox group link represents the Roblox group's ID.

![image](https://github.com/user-attachments/assets/7bb24c96-c411-4ed1-a31e-f4b2d66f2fe2)


## [Group Checker](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/group_checker.py)
This code has been updated to better accommodate erp account hunting needs. 

Copy paste the code, run it and enter the group ID. 

1 -> Returns a list of flagged users, potentially ERP accounts (depending on the type of group you're looking at). You can save the list into a txt file by clicking 1.

2 -> Returns a list of all users in the group.

**Responses may be heavily delayed or not work at all if groups with a lot of members are used as input. Give the terminal a breather.**


![image](https://github.com/user-attachments/assets/970635c9-569f-45f9-ba91-5457ee69c4cb)

![image](https://github.com/user-attachments/assets/a90a0ba7-9781-44ec-a895-ee4f3a14f3b4)



## [NSFW Group Checker](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/NSFW-groups-checker.py)
Checks if the given user is in a list of flagged NSFW/Inappropriate Roblox Groups. Returns the group links of the flagged groups the user is in, if found.

![image](https://github.com/user-attachments/assets/4057f30e-3831-4b3c-9853-632c597e554a)

While the group list is full of NSFW groups, there are many more out there which are not logged, you can add more group IDs into the list found in this section of the code ( `group_ids` ).


Example of how you'd add it:

`group_ids = [123, 1234, 12345]`

Assume this is the default group IDs list. Just add more IDs as the syntax goes.

`group_ids = [123, 1234, 12345, 123456, 1234567]`

There. You have added 2 more group IDs to the list.

![image](https://github.com/user-attachments/assets/64fab97d-3c4a-4a2b-8302-f8ca6a2f2542)

## [Terminated Friends Checker](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/terminated-friends-checker.py)

Generates a list of terminated friends of the given user within the terminal.
Run the Python file, enter the username/ID of the user, and the code shall start generating list of terminated friends.

![image](https://github.com/user-attachments/assets/ad8313c8-7b9a-4d78-9235-d77a945570e3)

If the user does not have any terminated friends, the process will end without generating a list.

![image](https://github.com/user-attachments/assets/384a527c-b7b7-47f0-8383-0dd7a16615de)


## [Retrieve Groups](https://github.com/OdinsEyeRBLX/RobloxSafetyUtilities/blob/main/Python/retrieve-groups.py)

Retrieves the group ID and link of all the Roblox groups a user is in.
Comes VERY handy in listing ERP groups.

![image](https://github.com/user-attachments/assets/72af54b8-5852-47d0-a1de-0b798f6d7148)
