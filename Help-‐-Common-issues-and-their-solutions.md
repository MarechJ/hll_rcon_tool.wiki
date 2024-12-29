Issue :  
### *I can't get into admin panel, CRCON returns a "CSRF" error*
Answer :   
You missed the [step #7 of the installation procedure](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#7-csrf-setup-required) (or you moved CRCON to a new VPS and forgot to redo that step)

***
Issue :  
### *I can't get to the CRCON interface at all*  
Answer :
- Check for your CRCON Docker containers statuses : 
  ```shell
  cd /root/hll_ronc_tool
  docker compose ps
  ```
  All should be up and running : 
  ![image](https://github.com/user-attachments/assets/57413dd2-91f1-4bd3-bd18-864a1cb4fffe)
  
  If all containers are up : 
    - check you're using the right url to access your CRCON.  
      By default, it's located in `http://(your VPS IP):8010` (first -or only- server)
    - On your PC : check for any firewall or proxy that could block your VPS IP and/or 8010 port.
    - On your VPS : check for any firewall or proxy that could block your PC IP.
  
  If one or more container(s) aren't up : 
    - try to relaunch CRCON : 
    ```shell
    cd /root/hll_ronc_tool
    docker compose up -d --remove-orphans
    ```
  
***