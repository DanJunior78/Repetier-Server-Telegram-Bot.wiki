# Configuration Tool - How to use

There are 2 ways to setup your configuration file (first prefered). 
1. If you use a Windows machine you could use the executable file: **RepetierBotSetup.exe**
2. You could use Python to run the the program with following dependencies: 
    * pip install python-tk
    * pip install ttkthemes

The program will start up with a user friendly GUI:

![First start of the GUI](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_01.JPG)

On the top you see the _file version_ which was loaded and _tool version_.

Following steps to finalize the setup:
1. Select your _language_ in the drop down menu for your convinience. **_(I am still looking for translation supporters for the setup and the main tool)_**
2. Fill in your _Repetier Server IP address_ and _port number_
3. Fill in your _Bot token_, given by the Telegram bot father.
4. Fill in your _Telegram ID_. If you don´t know how to get your personal ID. Go to your Telegram and look for the bot: **_@RawDataBot_**. If you start the bot you´ll directly receive a message. Your ID you´ll find at "chat": { "id": XXXXXXXXXX,

![Filled data](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_02.JPG)

5. Push the button _"Test"_
   The test routine will check the connectivity to the Repetier Server. You´ll get listed your connected printers.
   Aferwards it will send to your bot a test message.

![Message to your Bot](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_07.JPG)

![Successful test](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_03.JPG)

6. If everything went fine the button _"OK"_ will be released and you can save your file. The program will exit and you´re good to go with the main program

### Errors during the test

1. If you have filled in wrong IP or port of your Repetier Server:

![Wrong IP or port](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_06.JPG)

2. If you have filled in wrong Telegram ID:

![Wrong Telegram ID](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_04.JPG)

3. If you have filled in wrong Telegram token:

![Wrong Telegram token](https://github.com/DanJunior78/Repetier-Server-Telegram-Bot/blob/main/00_Pictures/QuickConfigTool_V1.0_05.JPG)





