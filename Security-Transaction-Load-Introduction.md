[Home](https://github.com/mrbray99/moneydanceproduction/wiki/Home)>[Extensions](https://github.com/mrbray99/moneydanceproduction/wiki/Extensions)>[Security Transaction Load](Security-Transaction-Load)>Security Transaction Load Introduction

## Purpose

Investment accounts in Moneydance have two types of accounts, the Investment Account itself which manages the cash balance and individual Security Accounts which handle an individual Security holdings.  The Security Account manages the value of the holding which is the number of shares times the current price plus any dividends/bonuses/costs.

This extension takes a .csv file of transactions and applies them to either the Investment Account or a Security Account.  Each file can only be applied to a particular Investment Account.

## File Format

The file must be a comma separated values file with an extension of .csv.  This file must have a header row with the field names in the first row.  Each column header must be separated by a comma and not have any commas in the text.

The file can contain as many columns as you like but it must contain the following:

* A transaction code that determines the type of activity on the account
* A Ticker code - the code that must match the Ticker on the Security Account (ignored for Investment Account transactions)
* A date of the transaction
* A value
* A Description

In addition it can contain a field for units, i.e. the number of shares in a buy or sale.

Values can have commas in them but the price with a comma must be deliminated by "". Descriptions can not have commas.

The Ticker codes can have the Exchange added to them.  The separator can be either a period (.) or a colon (:).  If you wish you can have the extension remove the Exchange before matching with the Moneydance security accounts.

## Using the Extension

Select the extension from the Extension Menu.  You will be presented with the following screen:

![securitytransload1label.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/securitytranload1label.jpg)

Click on the Choose File icon (1).  This will load the header information from the chosen file into the field selection drop down boxes (3,4,6, 7 and 8).

If you have previously saved the parameters this will also reload them from the file SecurityTransLoad.BPAM in the current Moneydance Document folder. For the first time it will present the following:

![securitytranload2label.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/securitytranload2label.jpg)

Do the following:

1. Select the columns for the six fields (3,4,6,7,8 and 9).  The first five must be selected and must be different fields. Field (9) is optional but if selected can not be the same as any other field
2. Determine whether or not the extension is to remove the Exchange from the Ticker (5)
3. Add Transaction Types (10)
This will allow you to enter one Transaction Type (see [Add](Add-Security-Transaction-Type)).

Once you have defined your transaction types it will look something like this:

![securitytransload4label.jpg](https://github.com/mrbray99/moneydanceproduction/blob/main/Images/securitytranload4label.jpg)

The Transaction Type (13) must match the text in the Type Field (3).  The Investment Type (15) is the type of Moneydance transaction and the Category (16) is the Moneydance Category to be used in the transaction.

You can change the any of the fields by clicking on the 'Chg' button (14).

4. Save the parameters(12).  If you do this the parameters are reloaded next time you use the extension once you have chosen the input file

5. Click on Load Data (11)

[Next](Add-Security-Transaction-Type)