# 1 - How to Access the Database
You can query the database using either:
* Metabase: Open source business intelligence tool that can run SQL queries, visualize data, and organize data into dashboards. This is hosted in an AWS EC2 Instance.
* Direct via AWS RDS: Using Python scripts or whatever other language you want. 

### Using Metabase: 
* To access the database via Metabase, you will need credentials. [Send an email](phil.crypto.metabase@gmail.com) to request access credentials. 
* If your request has been accepted, you should receive an intro email from the above email with your temporary access details. Follow the instructions in that email.
* Once you’re set up, you can log into Metabase [using this link](http://crypto-db-metabase.eu-central-1.elasticbeanstalk.com/).
* For more detailed instructions on how to use Metabase in general, head to the [Metabase documentation pages](https://www.metabase.com/docs/latest/getting-started.html). 
* For more details on the crypto database structure, read on below.


# 2 - Database Structure

## Database Schema
The crypto database is structured in two distinct sections: **Coingecko tables**, and **Coinmarketcap tables**, both housed within the same schema. The two sections are kept (relatively) separate as they come from two different API & Data sources and are updated differently.

You can find the schema diagram below, along with a description of the main tables.
![Database Schema](https://github.com/Phil123095/crypto-database/blob/9dbdf44b0f56307fab219910bce3aa6e47bfaa4d/documentation/Schema.png)


## A - Data from Coingecko (CG):
Most of the data from the Coingecko API is only pulled once in a coin's lifetime (sad). Therefore the main tables of interest are main, hist_prices, categories, and platforms. 

Expand the dropdown below for more.
<details>
<summary>CG Table Details</summary>
<br>

### A1 - main table:
* Update Cadence: 1x per Coin, when added to DB
* Contains the highest level information on each coin, and is used as the connecting table to all other CG tables. 
* When updating the CG section of the database, the python script compares the list of all coins pulled from CG API with all the coins in main, with the following outcomes:
> If coin is both in CG API list AND main table 
> * No action needed

> If coin IS IN CG API list but NOT in main table
> * Add coin to main table
> * Pull all info for coin and update other tables (info_table, hist_prices, etc.)

> If coin NOT IN CG API list but IN main table
> * Add coin ID to removed_from_cg
> * This has the effect of keeping the coins information saved, but labelling it as removed.

### A2 - info_table:
* Update Cadence: 1x per Coin, when added to DB
* Contains more detailed information regarding each coin: hash algorithm, market rank, different scores. 
* IMPORTANT: Dynamic values such as scores, ranks, etc. should not be used in any analysis, as these metrics are only updated ONCE in a coin's existence in the DB (when it is added to the DB)

### A3 - hist_prices:
* Update Cadence: 1x per Day for ACTIVE COINS (= Coins not in removed_from_cg)
* Contains full historical price data for every active coin, at a DAY level (i.e. data is updated once per day)

### A4 - platforms:
* Update Cadence: 1x per Coin, when added to DB
* Lists all the platforms a particular coin/project might be on. This is done by relating the ID of the specific coin with the ID of its platforms, platform name, and actual token/smart contract address.
* For example, ‘chainlink’ shows up on 5 platforms (platform_name): ethereum, xdai, binance-smart-chain, polygon-pos, huobi-token

### A5 - categories:
* Update Cadence: 1x per Coin, when added to DB
* Lists all tags that a particular coin/project might have (eg. ‘DeFi’, ‘Proof of Stake’, ‘NFT’, etc.)

### A6 - market_data:
* Update Cadence: 1x per Coin, when added to DB → IGNORE and use hist_prices instead :) 

### A7 - removed_from_cg:
* Update Cadence: Daily, based on any coins that are no longer on CG API.
* Lists all IDs for coins that are no longer on the CG website. 
*** This should be used to filter out any ‘dead’ coins.**
</details>
<br>



## B - Data from Coinmarketcap (CMC):

The CMC API structure is different to the one from CG. With CMC we can actually bulk-pull information for all the coins on CMC. This provides us with the big advantage of having more dynamic, up to date information. This is also why the tables in the CMC section will have ‘last updated’ timestamps. 
The one downfall is that CMC does not provide any historical price data to non-paying API users.

The structure of the CMC section of the Database is similar to that of the CG section

<details>
<summary>CMC Table Details</summary>
<br>

### B1 - cmc_main:
* Update Cadence: 1x Day for every coin
* Just like main for CG, this contains the primary information for every coin. 
* CMC provides an indicator as to whether a coin is active or not via the ‘is_active’ column.

### B2 - cmc_info:
* Update Cadence: 1x Day for every coin
* Contains more general info regarding a coin, such as its URL and description.

### B3 - cmc_tags:
* Update Cadence: 1x Day for every coin
* Same functionality as categories in the CG section, with the added benefit that tags can ‘cumulate’ over time for a given coin. This is thanks to the fact that every coin is updated daily, and every new row (= new tag) will have a timestamp for when it was added.

### B4 - cmc_platforms:
* Update Cadence: 1x Day for every coin
* Same functionality as platforms in the CG section.

</details>


# 3 - Database Uses
This section will walk you through a few example queries to get started. If you have any questions after this, do feel free to reach out.


## How to run queries in Metabase
To run these SQL queries in Metabase, follow these steps:
* Log into [Metabase](http://meta-crypto.eu-central-1.elasticbeanstalk.com/)
* Click on the "Write SQL" button in the top right of the screen (next to the settings icon)
* You should now be in the Metabase SQL interface. Happy querying!



### Example 1: Pulling Bitcoin Daily Historical Price:



* Once you're in the Metabase SQL editor, run the following query:

`select * from hist_prices where ID = 'bitcoin' and timestamp > '2017-01-01'`
* After a few seconds, you should now have the results: a table with historical prices!
* If you want to visualize the results, simply select 'Visualization' in the bottom left of the screen.
* Select 'Line' as the visualization option, and select 'timestamp' for the X-Axis, and 'price' for the Y-Axis. 
* If you now see the price graph for bitcoin, then congratulations!


