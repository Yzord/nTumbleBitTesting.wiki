Thank you for joining the Stratis nTumbleBit testing. As i said, i will give away 19 KVM's with software pre-installed so each of you can test this important piece of software.

All you need to do is give me your public SSH key (id_rsa.pub) so i can add it to the server. So i can shut down access to the server for unwanted people. Also you can login to the server without needing a password.

For windows please do this (made by Sigma)

```
How to generate keys in Windows with Putty
Step 1: Download Putty here: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html and install Putty
Step 2: Open the directory on where you have installed Putty (default: C:\Program Files\PuTTY) and open puttygen.exe
Step 3: Make sure the type of key to generate is set to RSA (NOT SSH-1 (RSA)) 
Step 4: Click generate and start moving your mouse
Step 5: Enter a password, you will need this later.
Step 6: Save the public and the private key in a location that only you can access. Make sure to save the private key as a *.ppk file
Step 7: Select the text from the textbox (rightclick, select all and copy) and save it in a *.txt file.
Step 8: Send the public key from step 7 to @badass.sx in a DM
Step 9: Open the putty client
Step 10: Enter the IP address that you got from badass
Step 11: In the left column, under Connection --> SSH --> Auth, import the *.ppk from step 6
Step 12: Under Connection --> Data use the username that @badass gave you as auto-login username
You can now save all these settings under Session and connect to the server. Use the password you created in step 5.
```

And for mac/linux please check https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2

All you need to do are some simple things, but it would be great to share EVERYTHING strange in the channel. Nicolas and I will always be there (specially me). 

After you have send me your SSH key i will give you the IP of your server. You can login to the server as follows:

```
sssh stratis@94.102.63.XX
```

Where XX is of course the last octet of the IP.

We work with "screen" on this server. This means you can execute a command and shut down your computer when you are done. If we didn't use screen and you shut down your terminal, the command also shuts down and it stops the process and that is not what we want.

Let me first explain the structure of the server. The software can be found in the following directory:

```
/home/stratis/NTumbleBit
```

When you access the server you will land automatically in the directory

```
/home/stratis/
```

The Stratis folder is the home folder of user Stratis which you logged in with. So to access the folder NTumbleBit you do the following

```
cd NTumbleBit
```

You can check in which directory you are with the following command:

```
pwd
```

It results in this:

```
stratis@TBclient1:~/NTumbleBit$ pwd
/home/stratis/NTumbleBit
```

Ok, so now we are in our working directory. Here is where all our magic begins.

# Updating the nTumbleBit software

Sometimes Nicolas will tell us to update the software. This means that he has pushed some changes to the repository of nTumbleBit. To update the software we need to do some steps which are very easy to do. So be sure you are in the NTumbleBit directory (and nowhere else, otherwise it won't work) and do the following:

```
git pull
dotnet restore
```

This will pull all changes and with the last command it will build the software to the latest modifications.

# Using screen

As said before, we are using screen for doing our testing. Screen is a neat tool to simulate more desktops in a command line interface. Also you can easily close this screen and let the command run in the background. If we didn't used this and we would logoff from the server the command would also shut down which we don't want.

Let us first create a new screen desktop

```
screen -S client
```

I name this client, because we are working with the TumbleBit client. As you perhaps may have noticed, a new screen in your existing screen opened up. Now do the following

```
ctrl+ad
```

You may have noticed that you have returned into your old screen, but in the background your freshly made screen is still running. You can do the following to check that

```
screen -ls
```

and you should see something like this

```
stratis@TBclient1:~/NTumbleBit$ screen -ls
There is a screen on:
	986.client	(08/13/2017 04:38:56 PM)	(Attached)
1 Socket in /var/run/screen/S-stratis.
```

This means a screen is running in the background and later on this screen will run your nTumbleBit client. It is safe now to log off your server, because in the mean time this screen will be still running.

You can easily connect to that screen by doing the following

```
screen -r client
```

And you will pop into the screen "client". Very easy. Play with this for a while until you are familiar with it. If done we can finally start out TumbleBit client.

**If you want to shut down your computer, be sure you do the "ctrl+ad" command to close the screen. Otherwise it will shutdown the service as well.**

# Installing Copay on your mobile

Download the Copay app from the [iOS App Store](https://itunes.apple.com/us/app/copay-bitcoin-wallet/id951330296?mt=8) or [Google Play Store](https://play.google.com/store/apps/details?id=com.bitpay.copay). Copay is also available for [home pc's](https://github.com/bitpay/copay/releases/tag/3.6.2). Go through the whole setup process and when it is done do the following:

1. Click the plus sign on the top right
2. Click "New personal wallet"
3. Give it a name and click "Show advanced options"
4. Turn on "Testnet" and click "Create new wallet"
5. Click "Settings"
6. Select your newly made wallet and click "More options" down under
7. Click "Wallet information" and scroll to down under
8. Copy the Extended Public Key and mail it to yourself.

# Starting the TumbleBit client

We need to change the "outputwallet.extpubkey" with the Extended Public Key you just mailed to yourself. So do the following: **(PLEASE NOTE: if you have send me the pubkey of Copay i already did this for you!!!)**

```
vi /home/stratis/.ntumblebit/TestNet/client.config
```

Go to the line "outputwallet.extpubkey" and change the tpub address to the tpub address you have. If you are using Copay as i have instructed be sure the line under the "outputwallet.extpubkey" is the same as:

```
outputwallet.keypath=0
```

Also ask me if the "tumbler.server" is still ok. If so, then save this file with

```
:wq
```

Open a screen with

```
screen -S client
```

Go to the TumbleBit client folder

```
cd ~/NTumbleBit/NTumbleBit.ClassicTumbler.Client.CLI
```

en then do this

```
dotnet run -testnet
```
When everything went ok it connects to the TumbleBit server and the whole process is starting. 

If you need to stop the client for whatever reason (updating the software for instance you can do:

```
CTRL + C
```

# What do I need to do?

Why am I asking for more testers? Because i got crazy of following 20 wallets and if the coins were landing into it. Also updating TumbleBit seems easy, but it is annoying work if you have to deal with 20 clients.

There are a few things you need to inspect. When you use screen and you are running the client, you will get some output on the screen. For now this is the only information you will see, but i have asked Nicolas to let the client build log files which you can send if there are troubles. But until then, we must depend on the output of the screen. So, please check a few times a day and read the output. If everything is the same color, it should be fine, but sometimes you will see a red error. We would like to know these kind of errors.

Ok, now some tips. To check the balance of your Bitcoin wallet on the server please do this

```
bitcoin-cli getinfo
```

You will see the balance of your Bitcoin wallet. If this is almost empty, you have to send the coins back which were landed into your Copay wallet. You check the balance of your Copay wallet as follows

* Open up Copay on your mobile
* Go to settings
* Scroll down until you see your wallet and click on it
* Scroll down and click on "More Options"
* Click on "Wallet Addresses"
* Click on "Scan addresses for funds"
* Wait at least one minute. It takes some time to scan all addresses
* You will see the balance on top.

This is also the way to check if the coins are landing into your output wallet after they were tumbled. When you started your client for the first time it can take a day before you see something. But please, check this often and if you don't see any balance, please contact me.

When you want to send the coins back to your wallet on the client, you have to do the following on the client

```
bitcoin-cli getaccountaddress ""
```

You will see the BTC address of the Bitcoin wallet. What you can do is create a new contact in Copay and connect this address to it. Then you can do the following to send the coins back with Copay

* Click on Send
* Click on the contact you have just created
* Click on the 3 dots in the top right (i'm on iOS, i dont know if Android is the same) and click on "Send max amount"
* Click on your wallet and send the coins back to your server