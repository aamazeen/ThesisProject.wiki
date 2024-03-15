# Variable and Method Definitions

## Classes
### Stock
Methods:
* \+ prices():list
* \+ prices(prices:list):void
* \+ returns():list
* \+ returns(returns:list):void
* \+ Stock(ticker:String, prices:list, returns:list):void
* \+ ticker():String
* \+ ticker(ticker:String):void


Variables:
* \- prices:list
* \- returns:list
* \- ticker:String

***

## Methods
* \+ buy_or_sell(prices:dict, weights:dict):dict
* \+ create_directory(directory:String, prefix:String):void
* \+ create_stock_objects(missing_stocks:dict):void
* \+ daily_steps():void
* \+ establish_current_positions():void
* \+ execute_orders(prices:dict, trade_decisions:dict):void
* \+ fetch_stock_data():dict
* \+ find_missing_stocks(prices:dict, returns:dict):dict
* \+ generate_csv_filename(prefix:String):String
* \+ get_most_recent_csv_file(directory:String, prefix:String):String
* \+ get_most_recent_file_for_prefixes(directory:String, prefix:String):dict
* \+ get_time_until_next_run():timedelta
* \+ is_market_open():bool
* \+ optimal_weights(returns:dict):dict
  * \+ objective(proportions:ndarray):ndarray
* \+ round_up(number:float, decimal_places:int):float
* \+ update_current_positions():void
* \+ update_stock_values(prices:dict, returns:dict):void
* \+ write_csv_file(directory:String, prefix:String):String

***

## Variables
* \+ current_positions:dict
* \+ directory_path:String
* \+ file_prefixes:list
* \+ list_of_stocks:list
* \+ market_open:bool
* \+ recent_files_for_prefixes:dict
* \+ stock_tickers:list
* \+ tz:StaticTzInfo
* \+ us_holidays:HolidayBase

***

## What stock data gets pulled?
* 'address1':String
* 'city':String
* 'state':String ('##' format)
* 'zip':String ('#####-####' format)
* 'country':String
* 'phone':String ('### ### ####' format)
* 'website':String
* 'industry':String
* 'industryKey':String (no caps or spaces)
* 'industryDisp':String
* 'sector':String
* 'sectorKey':String (no caps or spaces)
* 'sectorDisp':String
* 'longBusinessSummary':String (paragraph)
* 'fullTimeEmployees':int
* 'companyOfficers':list (of dictionaries)
  * 'maxAge':int (idk what this means)
  * 'name':String
  * 'age':int
  * 'title':String
  * 'yearBorn':int
  * 'fiscalYear':int
  * 'totalPay':int
  * 'exercisedValue':int
  * 'unexercisedValue':int
* 'auditRisk':int
* 'boardRisk':int
* 'compensationRisk':int
* 'shareHolderRightsRisk':int
* 'overallRisk':int
* 'governanceEpochDate':int
* 'compensationAsOfEpochDate':int
* 'maxAge':int
* 'priceHint':int
* 'previousClose':float
* 'open':float
* 'dayLow':float
* 'dayHigh':float
* 'regularMarketPreviousClose':float
* 'regularMarketOpen':float
* 'regularMarketDayLow':float
* 'regularMarketDayHigh':float
* 'dividendRate':float
* 'dividendYield':float
* 'exDividendDate':int
* 'payoutRatio':float
* 'fiveYearAvgDividendYield':float
* 'beta':float
* 'trailingPE':float
* 'forwardPE':float
* 'volume':int
* 'regularMarketVolume':int
* 'averageVolume':int
* 'averageVolume10days':int
* 'averageDailyVolume10Day':int
* 'bid':float
* 'ask':float
* 'bidSize':int
* 'askSize':int
* 'marketCap':int
* 'fiftyTwoWeekLow':float
* 'fiftyTwoWeekHigh':float
* 'priceToSalesTrailing12Months':float
* 'fiftyDayAverage':float
* 'twoHundredDayAverage':float
* 'trailingAnnualDividendRate':float
* 'trailingAnnualDividendYield':float
* 'currency':String
* 'enterpriseValue':int
* 'profitMargins':float
* 'floatShares':int
* 'sharesOutstanding':int
* 'sharesShort':int
* 'sharesShortPriorMonth':int
* 'sharesShortPreviousMonthDate':int
* 'dateShortInterest':int
* 'sharesPercentSharesOut':float
* 'heldPercentInsiders':float
* 'heldPercentInstitutions':float
* 'shortRatio':float
* 'shortPercentOfFloat':float
* 'impliedSharesOutstanding':int
* 'bookValue':float
* 'priceToBook':float
* 'lastFiscalYearEnd':int
* 'nextFiscalYearEnd':int
* 'mostRecentQuarter':int
* 'earningsQuarterlyGrowth':float
* 'netIncomeToCommon':int
* 'trailingEps':float
* 'forwardEps':float
* 'pegRatio':float
* 'lastSplitFactor':String (ratio)
* 'lastSplitDate':int
* 'enterpriseToRevenue':float
* 'enterpriseToEbitda':float
* '52WeekChange':float
* 'SandP52WeekChange':float
* 'lastDividendValue':float
* 'lastDividendDate':int
* 'exchange':String ('NMS')
* 'quoteType':String ('EQUITY')
* 'symbol':String (ticker)
* 'underlyingSymbol':String (also ticker?)
* 'shortName':String (company name)
* 'longName':String (also company name?)
* 'firstTradeDateEpochUtc':int
* 'timeZoneFullName':String
* 'timeZoneShortName':String ('EST' example)
* 'uuid':String ('b004b3ec-de24-385e-b2c1-923f10d3fb62' for MSFT)
* 'messageBoardId':String ('finmb_21835' for MSFT)
* 'gmtOffSetMilliseconds':int (positive or negative)
* 'currentPrice':float
* 'targetHighPrice':float
* 'targetLowPrice':float
* 'targetMeanPrice':float
* 'targetMedianPrice':float
* 'recommendationMean':float
* 'recommendationKey':String ('buy' example)
* 'numberOfAnalystOpinions':int
* 'totalCash':int
* 'totalCashPerShare':float
* 'ebitda':int
* 'totalDebt':int
* 'quickRatio':float
* 'currentRatio':float
* 'totalRevenue':int
* 'debtToEquity':float
* 'revenuePerShare':float
* 'returnOnAssets':float
* 'returnOnEquity':float
* 'freeCashflow':int
* 'operatingCashflow':int
* 'earningsGrowth':float
* 'revenueGrowth':float
* 'grossMargins':float
* 'ebitdaMargins':float
* 'operatingMargins':float
* 'financialCurrency':String
* 'trailingPegRatio':float