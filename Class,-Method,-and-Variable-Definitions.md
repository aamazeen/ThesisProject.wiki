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