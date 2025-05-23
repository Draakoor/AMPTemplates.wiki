What it does:
- automatically installs and updates cod4mwr multiplayer via steamcmd
- downloads auto_bots.gsc script and installs it
- downloads server.cfg and puts it in the correct place
- automatically install h1-mod or hmw-mod and updates it on boot automatically
- monitoring the gameserver and do autorestart on crash.

GOOD TO KNOW:  
**IF YOU ARE INSTALLING IT ON WINDOWS SERVER, YOU NEED TO CREATE A ADMINISTRATOR ACCOUNT, IT WILL NOT WORK WITH THE BUILT IN ADMIN (ALSO MENTIONED BY AMP DOCS)**  

Plans for the future:  
- maybe add linux support <=> need to add linxu installation steps into kvp (requirements etc...), need to add linux installation steps for updates.json
- <strike>open pull request to be merged into official templates  </strike> waiting for merge
- <strike> make a extra template for hosting multiple servers with shared game files </strike> not possible I guess fs_basepath and fs_homepath are write protected or not usable
  
  
Requirments: 
- A windows machine (virtual machine or bare metal with windows 10/11, windows server 2016 or newer core or with gui)
- Own a amp license (https://cubecoders.com/AMP the 10$ version is for most users enough)
- Own call of duty 4 modern warfare remasterd on steam (https://store.steampowered.com/agecheck/app/393080/)
- python (https://www.python.org/downloads/)
- git for windows (https://git-scm.com/downloads)
- ~~install steam client (https://store.steampowered.com/about/) and run it once~~ not needed anymore, add a regkey as update stage
- install python module requests system wide as admin (pip install requests)

Installation steps:
1. install amp with git and python (git and python musst be added to path/enviroment variables, so it is runable in cli with python/git)
2. add the templates to amp
 - on the main instance go to configuration => instance deployment => instance management => add **Draakoor/AMPTemplates:dev** to Configuration Repositories
![image](https://github.com/user-attachments/assets/e1459630-3cd0-4046-add9-284438502770)
3. go instances
4. create instance
5. select the template you want
![image](https://github.com/user-attachments/assets/296b481c-1f9f-4601-883c-c214c4b3a877)
6. install the server, you will be asked for steam credentials
7. setup your server under instance => hmw or h1mod instance => configuration => COD 4 MW Remasterd / HorizonMW
![image](https://github.com/user-attachments/assets/1df251d6-0382-42dc-bc95-e735c4574c27)
8. go to configuration then security and privacy and enable allow user-defined passwords
![image](https://github.com/user-attachments/assets/cb10774e-3f2d-4cbd-9611-c4038a440358)
9. go to configuration then security and privacy then generic config enter your admin password there and click safe.
![image](https://github.com/user-attachments/assets/38604e9c-9cdd-4ff5-8901-3a9de267ae05)
10. add adminpassword to your iw4madmin instance as well the log path
![image](https://github.com/user-attachments/assets/2c8478b6-45f9-44f5-88da-799ded106833)

11. if you run hmw on windows and everything else on linux (like me :D) you can run the python runner instance with the iw4madmin gamelog server 
![image](https://github.com/user-attachments/assets/7deec9c0-9d94-4d18-8f8d-9a9c70a93f24)

![image](https://github.com/user-attachments/assets/d75f4543-394e-405e-8bf6-bcc3bd853f8e)

12. Run iw4madmin with the dotnet runner if needed
![image](https://github.com/user-attachments/assets/f89f1ee9-2ad1-4c04-9a4a-d0191ebf2ec3)

