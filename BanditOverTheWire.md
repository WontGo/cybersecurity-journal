# These are my notes for OverTheWire's Bandit wargame, I will not include the passwords I've found just how I got to it. 
### Keywords and their meanings: C means Challenge

## Level 0:
Challenge: ssh into bandit0 with a port number.  
This was my first time using the terminal so I spent quite a while Googling, 
eventually I found the answer.   
`ssh -p PORT USERNAME@SERVER-IP`   
notes: I spent a lot of time struggling with where to put what, mainly was confused that the username was inputed in the terminal rather than within the server.

## Level 0 --> 1:
C: open the file called `readme`  
Spent a lot of time trying to figure out how to do this, ended up on `scp` which can transfer a copy of a file(s) to a local destination.   
Next day found out that `cat` allows you to view the contents of a file within the terminal.   
`cat readme`

## Level 1 --> 2:

