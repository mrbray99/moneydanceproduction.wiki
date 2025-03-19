[Home](https://github.com/mrbray99/moneydanceproduction/wiki/Home)>[Extensions](https://github.com/mrbray99/moneydanceproduction/wiki/Extensions)>[Quote Loader](https://github.com/mrbray99/moneydanceproduction/wiki/New-Quote-Loader)>[Securities](https://github.com/mrbray99/moneydanceproduction/wiki/Quote-Loader-Securities)>Alpha Vantage

Alpha Vantage is an API mainly aimed at the US market.  You can use it for free but there are some restrictions:

1. You must have an API Key: see [Alpha Vantage API Key](https://www.alphavantage.co/support/#api-key)
2. You must enter the key into the parameters see [Parameters Page](https://github.com/mrbray99/moneydanceproduction/wiki/Quote-Loader-Parameters).
3. If you obtain a free API Key you will be restricted to 25 quotes a day.  You can purchase a premium API key to obtain larger numbers of quotes.

Alpha Vantage is aimed at the US market, however, it does support a small number of foreign exchanges.  These are:

* London Stock Exchange: LON
* Toronto: TRT
* Toronto Ventures: TRV
* Germany - XETRA: DEX
* Germany - Frankfurt: FRK
* Euronext - Paris: PAR
* Euronext - Amsterdam: AMS
* Euronext - Lisbon: LIS
* Euronext - Brussels: BRU
* China - Shanghai: SHH
* China - Shenzhen: SHZ
* India - BSE: BSE

Alpha Vantage does not return the currency of the stock, you must set the Moneydance Security currency to the appropriate currency.  This precludes the use of the Pseudo Currencies (GBX, GBp etc) as these are not valid Moneydance currencies.