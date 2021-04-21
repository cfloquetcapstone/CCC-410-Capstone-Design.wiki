## Pre-Flight Requisite Check:
 - Before obtaining a consumer secret & key I had to become [register to become a verified seller](https://www.bricklink.com/v2/api/register_consumer.page). 
 - I also had to submit proof of address & inventory to Bricklink via an official email, and waited around 2 weeks to be approved as a seller (and thus gain access to their API). 
 - **Insert image here**
 - We now need to add an access token to our existing Bricklink account. 
 - I would strongly advise against adding 0.0.0.0/0 as the 'allowed ip' for security reasons, as I've seen some guides and forums suggest this to new & incoming folks. This essentially allows anyone on the planet to access your BrickLink store if they present the correct authentication, no matter where they are accessing it from. 
 - **Insert image here**
 - If you have not already installed it, **be sure to download Visual Studio Code** on whatever platform you will be running this on, in my case it is the Ubuntu 18.04 desktop. 

## Begin Install:
 - This guide will go over the installation & configuration of the BrickLink API using Python and OAuth on Ubuntu 18.04, and not cover any commands to use on any other distros or platforms. 
 - Let's grab an update and make a directory to store our API files in. 
```
cfloquet@cfloquet-desktop:~/Documents$ sudo yum update -y
cfloquet@cfloquet-desktop:~/Documents$ mkdir bricklink_api 
```
 - Now we can open up Visual Studio Code and use [CTRL-K] + [CTRL-O] to open up the newly created `bricklink_api` folder wherever you created it. 
 - I copied a user's sample config [they uploaded to GitHub](https://github.com/BrickBytes/bricklink_api/blob/master/bricklink_api/auth.sample.json) and saved it as my own `auth.sample.json` before copying it and creating a new `auth.json`:
```
{
  "ConsumerKey"   : "here",
  "ConsumerSecret": "here",
  "TokenValue"    : "here",
  "TokenSecret"   : "here"
}
```


cfloquet@cfloquet-desktop:~/Documents/bricklink_api$
