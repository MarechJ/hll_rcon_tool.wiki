# Installation

### *I can't get into admin panel, CRCON returns a "CSRF" error*
Answer :   
You missed the [step #7 of the installation procedure](https://github.com/MarechJ/hll_rcon_tool/wiki/Getting-Started-%E2%80%90-Installation#7-csrf-setup-required) (or you moved CRCON to a new VPS and forgot to redo that step)

***

# Connection

### *I can't get to the CRCON interface*  
Answer :
- Check for your CRCON Docker containers statuses : 
```shell
cd /root/hll_ronc_tool
docker compose ps
```

***