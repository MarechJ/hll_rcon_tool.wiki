Many procedures will require to enter commands on the distant VPS using a Secure SHell (SSH) terminal.  

You'll need to use a SSH client.  
Here are some you can use :  

| | Windows | macOS | Linux |
| --- | --- | --- | --- |
| Built in | PowerShell | Terminal | Terminal |
| Third-party | [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) | [Terminus](https://terminusapp.com/)<br />[iTerm2](https://iterm2.com/) | |

> [!NOTE]  
> The example below will show how to use the Windows built in "PowerShell" tool.  
> To launch it, open the Start menu, search for "Windows PowerShell".  

#### Entering an SSH session

> [!NOTE]  
> You will get SSH connection IP, port, and "root" user credentials from your VPS provider.  
>  
> Some Ubuntu Linux distributions disable the "root" user and `/root` folder by default.  
> In these, your default user is "ubuntu", using `/home/ubuntu` as default folder.  
>  
> As "ubuntu" isn't "root", you'll have to grant him "root"'s permissions using the `sudo`command :  
> Example : `sudo <command> <options> <arguments>`  
> Example (restarting Docker containers) : `sudo docker compose up -d --remove-orphans`  
>  
> See [this page](https://documentation.ubuntu.com/server/how-to/security/user-management/)'s instructions if you want to enable "root" on Ubuntu.  

This example is using Windows's Powershell :  
To connect to the VPS, enter this command (replace `123.123.123.123` with your VPS IP).  
```
ssh root@123.123.123.123
```
You'll get a password prompt.  
Enter the "root" user's password (it won't display for security reasons), then press the [Enter] key.