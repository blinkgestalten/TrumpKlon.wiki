![TrumpKlon Install Step 2](https://github.com/blinkgestalten/TrumpKlon/blob/master/Images/TrumpKlonInstall1.png)  

Before you can start with Image creation, you Need to download [PiBakery](http://www.pibakery.org/) tool.

PiBakery is a tool for easily setting up SD cards with a specially configured Raspbian image.
For TrumpKlon we need a Raspbian image with the Mono package and the TrumpKlon software.
Follow these steps to create the TrumpKlon Raspberry Pi image on the SD Card:

1. Donwnload [PiBakery Version 0.38](https://github.com/davidferguson/pibakery/releases/download/v0.3.8/PiBakery.Setup.exe)  

Just in case you are wondering why the download is so big: it contains a full Raspbian Image.

2. Download the [latest TrumpKlon release zip](https://github.com/blinkgestalten/TrumpKlon/releases/download/v1.04/TrumpKlon104.zip).  

Note: the zip contains the install script for PiBakery.
There is no need to download any other files from the TrumpKlon github project. 
The PiBakery install script is all you need.

3. Insert your SD card

4. Run PiBakery

5. Click the "Import" icon on the upper right of the PiBakery window.

6. Click the "Write" icon on the upper right of the PiBakery window.

7. In the "SD card" combo box, select the drive containing your SD card.

8. In the "Operating System" combo box, select "Raspbian Full".

9. Click "Start Write" to start writing the Raspberry Pi image to the SD card.
The write operation will take quite a while (~ 10 minutes).

Now you are ready to proceed with the next install step: [automatic install of TrumpKlon](https://github.com/blinkgestalten/TrumpKlon/wiki/Step-3:-Run-the-Automatic-Install-of-TrumpKlon).