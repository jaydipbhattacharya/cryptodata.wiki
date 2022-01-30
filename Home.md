# Basic Data for fundamental analysis on crypto currencies #
## GIT Project : https://github.com/jaydipbhattacharya/cryptodata ##
## Motivation ##
For long term crypto currency investors , it is important to focus on fundamental analysis , rather then technical analysis. There  is a huge amount data that can be used for fundamental analysis from various market data providers. However, not one of them , by itself ,  has all the desired data . This is an attempt to  consolidate important market and reference data across crypto currencies from 
1. [coingecko API](https://www.coingecko.com/en/api/documentation)
2. [coinmarketcap API](https://coinmarketcap.com/api/documentation/v1/#section/Endpoint-Overview).
3. [coin API](https://docs.coinapi.io/#md-docs). 

At the minimum you will need the below basic data from fundamental analysis on crypto currencies 

1. Market Capitalization -- this is picked up from the exchange that has the highest market volume. You probably want to focus on a certain range of market caps for you analysis. For example, to focus  potential good future bets -- you want to focus on something that is not too small or too large 

2. Market Volume -- daily traded volume in the major exchange. Again you want to focus on a market volume that make sure the crypto assets are traded seriously. Ideally you should focus on days to liquidate = Market Cap/Market Volume as a good  benchmark. 

3. Major exchange -- if a crypto  currency is traded in an obscure exchange, be careful.  We  provide a trust score on the exchange( coming from coingecko) to help you with this 

4. Adoption  -- Number of actively managed portfolios that have assets based on this crypto.  
However, proof of adoption is hard to  capture numerically -- this is the  most approximate that I can find -- best is to research , once you set on a set of cryptos based on market cap/market volume/days to liquidate and exchange info

5. Consider market dilution by taking supply metrics -- esp important for long term investors. eg if all the MAX supply were to be issued it will significantly erode the value of crypto
Understand the below
* max supply = number of coins already produced + number of yet to be  produced
* total supply = number of coins already produced - number of coins destroyed ( aka burned ) 
* circulating supply = total supply - coins in escrow ( such as locked for staking ), This is used to calculate market cap. This is the amount available for transactions.

## Technical Stuff ##
you can check out the project from this github location [cryptodata project](https://github.com/jaydipbhattacharya/cryptodata)
You can directly import this in pycharm using  pycharm github plugin. 
Currently this project uses a local SQL Server data base ( free  ) 
Specifically this is how you get the project - using pycharm
1. Close all projects
2. This gets you to a screen to import from VCS
3. Import the  project , and set up python interpreter( Settings -> Cryptodata project )
4. Import unresolved python packages ( pandas, requests, pyodbc )
5. Install free SQL server from MS, use windows authentication.
If you dont want to deal with SQL server comment out the write_df() calls, and use the debugger to look at the pandas dataframe objects to see what kind of data is being captured.
6. get API ACCESS TOKENS and put them in c:\users\<userid.\Documents\newtokens.txt file 

|TOKEN KEY|Description|
|---|---|
|X-CMC_PRO_API_KEY|your coin market cap API tone|
|X-CoinAPI-Key|your coin API token|

This is actively under development and will get enhanced with new data on regular basis.
**If you want to collaborate , please send access request for code check in in github**

## Description of captured data ##
currently two tables are saved 
select * from crypto_curr   -- the crypto currency data by symbol, by date , every day about 8000 records get added, one for each crypto 
select * from crypto_exchange --- exchange details of major exchanges , by date, everyday about 300 records. This data is more or less static, except for the some BTC equiv volume 

### Crypto ticker data description
|Field name|Description|
|---|---|
|adoption|No of actively managed portfolios holding   assets related to this crypto|
|circulating_supply|currently circulating , currently available for transactions|
|cmc_rank|Coin market cap rank|
|cob|business date|
|coingecko_mktcap_rank|Coingecko's proprietary ranking of market cap|
|exchange_id|exchange symbol|
|fully_diluted_market_cap|Fully diluted marketcap ( when all MAX supply is issued )|
|market_cap|Market Cap in USD|
|market_cap_dominance|market cap relative to total crypto universe|
|max_supply|MAx supply ( eg 21 million for Bit coin )|
|name|lomg name of crypto currency|
|price|today price in USD|
|symbol| exchange ticker symbol of the crypto - eg BTC |
|total_supply|circulating supply + supply that is locked and can not be used for transactions|
|volume_24h|today;s volume in USD|
|volume_change_24h|chnage in vol %|

### Exchange details description
|Field name|Description|
|---|---|
|cob|business date|
|exchange_data_source|data source ( eg coingecko)|
|id|exchange id - eg BINANCE|
|exchange_name|full name|
|trust_score|trust scrore of exchange published by coingecko|
|trust_score_rank|rank based on above|
|trade_volume_24h_btc_normalized||

## Tables ##
```
USE [master]
GO

/****** Object:  Table [dbo].[crypto_curr]    Script Date: 1/30/2022 2:45:25 PM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[crypto_curr](
	[cob] [date] NULL,
	[symbol] [varchar](30) NULL,
	[name] [varchar](200) NULL,
	[exchange_id] [varchar](30) NULL,
	[price] [float] NULL,
	[max_supply] [float] NULL,
	[circulating_supply] [float] NULL,
	[total_supply] [float] NULL,
	[volume_24h] [float] NULL,
	[volume_change_24h] [float] NULL,
	[market_cap] [float] NULL,
	[fully_diluted_market_cap] [float] NULL,
	[coingecko_mktcap_rank] [float] NULL,
	[cmc_rank] [float] NULL,
	[market_cap_dominance] [float] NULL,
	[adoption] [int] NULL
) ON [PRIMARY]
GO
```
|index_name	|index_description	|index_keys |
|---|---|---|
|crypto_curr_index	| nonclustered, ignore duplicate keys, unique located on PRIMARY|	cob, symbol|

```
USE [master]
GO

/****** Object:  Table [dbo].[crypto_exchange]    Script Date: 1/30/2022 2:59:34 PM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[crypto_exchange](
	[cob] [date] NULL,
	[exchange_data_source] [varchar](50) NULL,
	[id] [varchar](50) NULL,
	[exchange_name] [varchar](100) NULL,
	[trust_score] [float] NULL,
	[trust_score_rank] [int] NULL,
	[trade_volume_24h_btc_normalized] [float] NULL
) ON [PRIMARY]
GO
```
|index_name	|index_description	|index_keys|
|---|---|---|
|crytpo_exchange_index|	nonclustered, ignore duplicate keys, unique located on PRIMARY	|cob, id|