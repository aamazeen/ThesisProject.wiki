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
* \+ fetch_stock_data():dict
* \+ find_missing_stocks(temp_stock_data:dict):dict
* \+ is_market_open():bool
* \+ to_buy_or_not_to_buy(temp_stock_data:dict, current_positions:dict):dict
* \+ to_sell_or_not_to_sell(temp_stock_data:dict, current_positions:dict):dict
* \+ update_stock_values(stock_objects:list):list
* \+ update_ticker_list():list

***

## Variables
