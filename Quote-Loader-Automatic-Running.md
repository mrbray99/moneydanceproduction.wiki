[Home](https://github.com/mrbray99/moneydanceproduction/wiki/Home)>[Extensions](https://github.com/mrbray99/moneydanceproduction/wiki/Extensions)>[Quote Loader](https://github.com/mrbray99/moneydanceproduction/wiki/New-Quote-Loader)>Automatic Running

Quote Loader will automatically download and save the prices/rates for your Securities and/or Exchange Rates.  It does this by running in the background.

Moneydance loads all of its registered Extensions when it is started.  Quote Loader uses this facility to determine if automatic running is required and when it should occur.

Quote Loader reads its Parameters and determines if an auto run is required.  It will start the run straight away if one is due.  If one is not due Quote Loader will check every hour to see if one is due.  If one is due Quote Loader will attempt to start an automatic run.  If you have Quote Loader open you will receive this message:

![quoteloadtryingtorun.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloadtryingtorun.jpg)

On the other hand if you try to open Quote Loader when an automatic run is running you will receive this message:

![quoteloadrunningmessage.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloadrunningmessage.jpg)

You can see when Quote Loader has finished as there will be a message in the Moneydance Status Bar at the bottom of the screen.

On an automatic run Quote Loader will keep track of which quotes were unsuccessful.  If there are any problems you will receive this message:

![quoteloadautoerrors.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloadautoerrors.jpg)

After receiving this message open Quote Loader and the Price Date of those lines in error will be Red and will have an asterisk to the right of the date as shown here:

![quoteloaderrlines.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloaderrlines.jpg)

## Setting up Automatic Running ##

Automatic Running is set up on the Parameters tab.  The top half of this screen has the Automatic Running Parameters which look like this:

![quoteloadparmautolabel.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloadparmautolabel.jpg)

The Automatic Running parameters are split into two sets, one for Securities and one for Exchange Rates.  Both sets work the same.

Before you set the parameters in each set you need to select when Automatic Running should start.  You do this by choosing the time using the Time of Run parameter (1).  The options are 'At Startup' or an hour between 02:00 and 24:00.  **Please note that for Quote Loader to do its Automatic Run, Moneydance must be running.**.  However, if Moneydance is not running when a Quote Loader Automatic Run is due it will run the next time you start Moneydance.

To set up Automatic Running for Securities and/or Exchange Rates you need to set up the period Quote Loader should run.  Select field (2) for Securities and (3) for Exchange Rates.  You will be presented with the following options:

![quoteloadperiod.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloadperiod.jpg)

Depending on which option you choose you will be presented with different choices.  These are:

### Daily ###

![quoteloademptydaily.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloademptydaily.jpg)

You need to set the Next Run date (6) or (8) to the date you wish the runs to start.

### Weekly ###

Choose the day of the week you wish the Automatic Run to occur using this screen:

![quoteloademptyweekly.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloademptyweekly.jpg)

### Monthly ###

Choose the day of the month you wish the Automatic Run to occur using this screen:

![quoteloademptymonthly.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloademptymonthly.jpg)

### Quarterly ###

Choose the day of the quarter you wish the Automatic Run to occur using this screen:

![quoteloademptyquarterly.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/quoteloademptyquarterly.jpg)

### Annual ###

You need to set the Next Run date (6) or (8) to the date you wish the runs to start.

### Run Dates ###

Fields (4) and (5) show the date of the last run.  Fields (6) and (8) show the planned next run dates.  You can change these by clicking on the date and selecting the required date.

If you wish to change the days you entered when choosing the period click on fields (7) or (9) and the appropriate screen for the chosen period will be redisplayed.

## Setting it all going ##

** Quote Loader reads its Automatic Run parameters when it is loaded.  Any changes made on this screen will be saved automatically but they will not be enacted.  To enact the changes you need to either click on 'Recalculate Next Run' (11) or restart Quote Loader.  To show that the parameters have been changed and not enacted the text at (10) will be in Red.**