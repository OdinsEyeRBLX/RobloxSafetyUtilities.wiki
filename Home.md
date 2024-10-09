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
