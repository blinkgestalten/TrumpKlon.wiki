![TrumpKlon Install Step 4](https://github.com/blinkgestalten/TrumpKlon/blob/master/Images/TrumpKlonInstall3.png)  

You are almost there! The remaining setup steps are a piece of cake.

For the configuration step, you might want to change the keyboard layout to your favourite region.
Just launch Raspberry Pi Configuration via Menu "Preferences"/"Raspberry Pi Configuration",
select the "Localisation" tab and click the "Set Keyboard..." button.

For configuration, you need to enter the details of the Twitter app you created in Step 1.
Manually typing this data is error prone, therefore it is strongly recommended to copy/paste the data instead.
The best idea is to create a text file with all Twitter data as described in step 1.
Copy this text file to an USB stick and connect the USB stick to your Raspberry Pi.

![Twitter Sample Data](https://github.com/blinkgestalten/TrumpKlon/blob/master/Images/05_TwitterDataSample.png) 

1. On the Raspberry Pi, open a command shell

2. Type "`cd ElektroKlon`" to change to the ElektroKlon directory

3. Type "`./Configure.sh`" to start the configuration program

4. At the "`1) ConsumerKey`" prompt, enter your Twitter ConsumerKey, confirm it with the enter key.  

Hint: if you copied the consumer key from the text file mentioned above,
then you may paste it by right-clicking the mouse in the console window.
The right-click opens a context menu with a "Paste" entry.  


5. At the "`2) ConsumerSecret`" prompt, enter your Twitter ConsumerSecret, confirm with the enter key

6. At the "`3) AccessToken`" prompt, enter your Twitter AccessToken, confirm with the enter key

7. At the "`4) AccessTokenSecret`" prompt, enter your TwitterAccessTokenSecret, confirm with the enter key

8. At the "`5) ScreenName`" prompt, enter your ScreenName (the Twitter account name), confirm with the enter key

9. Now the configuration data is saved to file `ElektroKlon.exe.config` and the configuration program terminates.
You are prompted to verify your inputs. It is a good idea to do that. Really.
In case of typos in your Twitter data, open file `ElektroKlon.exe.config`, fix the typos and save the changed file.

10. You are now ready to test your Twitter connection: type "`./Test.sh`" to start the test program.

The test program prompts you with the Twitter parameters again and tries to send a tweet.
If the test program terminates with message "`Twitter update succeeded!`", 
then everything went fine and TrumpKlon is properly set up.

11. You might want to configure your Raspberry Pi now.
It is recommended to set the correct timezone, so that TrumpKlon twitters for you 
at reasonable office hours (at around 9:00, 11:30, 14:45, 18:30, 21:30).

To set the timezone, open the Raspberry Pi Configuration dialog from the applications menu:
click the raspberry icon in the upper left, then click "Preferences", 
then click "Raspberry Pi Configuration".

In the "Raspberry Pi Configuration" dialog, click the "Localisation" tab,
then click the "Set Timezone..." button. Choose the appropriate timezone and 
close all configuration dialogs by confirming with "OK".

12. Reboot your Raspberry Pi to launch TrumpKlon.
From now on, TrumpKlon will automatically be launched after every boot.
