# Variable and Method Definitions

## Classes
### Stock
Methods:
* \+ company_name():String
* \+ company_name(company_name:String):void
* \+ current_price():float
* \+ current_price(current_price:float):void
* \+ open_price():float
* \+ open_price(open_price:float):void
* \+ Stock(ticker:String, open_price:float, current_price:float, year_high:float, year_low:float, company_name:String):void
* \+ ticker():String
* \+ ticker(ticker:String):void
* \+ year_high():float
* \+ year_high(year_high:float):void
* \+ year_low():float
* \+ year_low(year_low:float):void


Variables:
* \- company_name:String
* \- current_price:float
* \- open_price:float
* \- ticker:String
* \- year_high:float
* \- year_low:float

***

## Methods
* \+ create_stock_objects(missing_stocks:dict):void
* \+ daily_steps():void
* \+ execute_orders(temp_stock_data:dict, trade_decisions:dict, portfolio_positions:dict):void
* \+ fetch_stock_data(stock_tickers:list):dict
* \+ find_missing_stocks(temp_stock_data:dict):dict
* \+ is_market_open():bool
* \+ to_buy_or_not_to_buy(temp_stock_data:dict, current_positions:dict):dict
* \+ to_sell_or_not_to_sell(temp_stock_data:dict, current_positions:dict):dict
* \+ update_stock_values(temp_stock_data:dict):void
* \+ update_ticker_list():list

***

## Variables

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