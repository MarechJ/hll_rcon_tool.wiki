🧭 You are here : [Wiki home](https://github.com/MarechJ/hll_rcon_tool/wiki/Home) / User Guide / Main interface / Automods / [Name Kicks](https://github.com/MarechJ/hll_rcon_tool/wiki/User-Guide-%E2%80%90-Main-interface-%E2%80%90-Automods-%E2%80%90-Name-kicks)
***

This automod can deny entry to the server to a player because of his pseudo.

Example : you do not want players pseudos with :  
- "cyrillic characters only", "chinese character only", "digits only"  
- any offending terms, like "nazi" or "fuck"

You'll have to know how to write regular expressions.  
These aren't easy to master, but you can hire an AI to write them for you.

Try to ask https://chatgpt.com/ : 
```
I'd like you to write a regular expression that should be true idf there is no alphabetical character in the string.
```
Gives this result : `^[^a-zA-Z]*$`

```
I'd like you to write a regular expression that is true when there is "nazi" or "fucker" substrings in the string
```
Gives this result : `\b(nazi|fucker)\b`

If you intend to write and test your own, you can use testing tools like https://regex101.com/

