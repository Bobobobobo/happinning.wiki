1. pem key. can be found [here](https://www.dropbox.com/s/t9160dzstyc6ubi/happinning.pem)

2. use command
> ssh -i happinning.pem ubuntu@ec2-54-255-58-213.ap-southeast-1.compute.amazonaws.com

* you might want to .pem file public by 

> chmod 400 happinning.pem

***

I setup small sandbox in /~/nodetest/helloworld.js
play with node by
> node helloworld.js