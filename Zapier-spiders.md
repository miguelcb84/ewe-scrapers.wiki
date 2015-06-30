# Zapier spiders

Two spiders have been developed: a app spider (that scrapes channels), and a zapp spider (that scrapes rules).

## App spider

This spider crawls zapier's zappbook and scrappes information about all **channels**.

**Class:** ZapierChannelSpider

**Spider name:** zapier_channels

**Starting url:** https://zapier.com/zapbook/

#### Usage:

scrapy crawl zapier_channels

This spider requires no authentication.

The crawling strategy is quite straight forward: it extracts the URL of the app from the starting URL, as well as the title, description and category of the app; and then scrapes the logo, the events generated and the actions provided from the URL of the app.

## Zapp spider

This spider crawls zapier's zappbook and scrappes information about all **rules**.

**Class:** ZapierRuleSpider

**Spider name:** zapier_rules

**Starting url:** https://zapier.com/api/v3/recipes?per_page=15&page=1

#### Usage:

scrapy crawl zapier_rules

This spider requires no authentication.

This spider extracts information from Zapier API. Thus, instead of parsing html pages, this spider works with json objects. 

The crawling strategy consist on sequentially consult the API until all pages of zapps are scrapped. To do so, it starts with the first page, and each query to the API also returns a reference to the next page that should be consulted. Thus, the spider follows these references to carry on with the scrapping process until no more zapps are available.

This strategy allows the spider to always ask for all zapps, regardless the list of zapps increases.

The matching between the zapier api fields and scraping fields is as follows (*zapier_field > crapy_field*):

|  Zapier field 	         | Scrapy item field  |
|---	                         |---	              |
| object['title']                | 'title'  	      |
| object['description']          | 'description'      |
| contextualize(object['url'])   | 'id'  	      |
| contextualize(object['url'])   | 'url'  	      |
| object['read_data']['action']  | 'event'  	      |
| object['read_data']['selected_api']  | 'event_channel'     |
| object['write_data']['action']  | 'action'  	      |
| object['write_data']['selected_api']  | 'action_channel'  	      |
| object['write_data']['params']  | 'rule'  	      |
| object['used_human']           | 'times_used'  	      |
| object['used_score']           | 'times_favorite'  	      |
| "http://zapier.com"            | 'supported_by'  	      |
