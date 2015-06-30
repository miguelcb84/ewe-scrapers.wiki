# Ifttt spiders

Three Ifttt spiders have been developed a channel spider and two recipe spiders (with two different crawling strategies). 

The preferred spider for scraping channels is `ifttt_channels`, and the preferred spider for scraping channels is `ifttt_rules`.


## Ifttt channel spider

This spider crawls ifttt and extracts all information of all channels 
linked in the channel index page (/channels).
        

**Class:** IftttChannelSpider

**Spider name:** ifttt_channels

**Starting url:** https://ifttt.com/channels/
    
#### Usage:

    scrapy crawl ifttt_channels

    scrapy crawl ifttt_channels -t jinja -o output/ifttt_channels.rdf

This spider requires no authentication.
        
This is a complex crawler that extracts information from different pages:
        
* First, from channels-index-page (/channels) the links of the 
  channel pages as well as the category of each of them is extracted.
* Second, from the channel page, the rest of the information about the 
  channel is extracted, and also, the links to the related triggers and 
  actions.
* Finally the trigger and action pages are scraped and the information 
  from events and actions is appended to the channel. 
          
Each request is completing the information from the channel, thus all 
of them need to be performed in sequence to compile all the information.
        
From the channel-index-page, the category is passed to the channel-page 
requests. Then, all trigger/action requests are constructed. In this 
case, they are organized as a sequence, and the requests are, one by 
one, completing the information of the channel.
        
The sequence of requests is handled as follows:
        
1. First, it is constructed by the `parse_channel` method using the 
   links to triggers and actions from the action page. The requests 
   are appended to a list. The callback is conveniently assigned: 
   `parse_event` for trigger links, and `parse_action` to action 
   links.
2. Secondly, the first request is popped from the list. The rest of the 
   list is passed as metadata to this request, as well as the channel 
   (particularly, the `loader` object used). That request is returned
   to be processed by scrapy.
3. Then, the callback method is called once the data is scraped from 
   the requested URL. This, constructs a Event/Action item that is 
   given to the channel loader (from the meta). The next request is 
   popped from the list, and steps 2 and 3 are repeated until the 
   sequence is empty. Helper method `_dispatch_request` is in charge of
   handling the sequences.



## Ifttt Rule spider (by id)

This spider scrapes ifttt recipe pages to extract the rules.

**Class:** IftttRulesSpider

**Spider name:** ifttt_rules

**Starting url:** https://ifttt.com/login/

**Spider args:**

  * username: the username credential.
  * password: the password for the given username.
  * from_rule: the lowest limit of the range of rule ids that are considered
  * to_rule: the highest limit of the range of rule ids that are considered

#### Usage:

    scrapy crawl ifttt_rules -a username=<username> -a password=<password>

    scrapy crawl ifttt_rules -a username=<username> -a password=<password> -a to_rule=100000 -t csv -o ifttt_rules.com
        
The strategy followed consist on getting the recipes by id. 
The URL of the recipe consist on an id and a slug, however giving the 
id, the server redirects to the correct recipe URL is that exists.
Thus, the spider hit all recipe ids and scrapes those that exist.
        
This spider requires authentication since a the information provided 
by the recipes is different whether the user is logged in or not. 
        
The crawling sequence is as follows:
        
  1. Hit the login page (/login) and perform a login using a `FormRequest`. 
     That includes the "authenticity_token".
  2. If login process fails, the process is over. We know it failed if it 
     redirects to the login page again.
  3. If the login process succeeded the recipe URLs are scraped one by one, 
     using its simple pattern /recipes/<count>. In those cases the recipe 
     exist, the response will redirect to the URL of the recipe.
  4. Once the URL of each recipe is reached, the rule is scraped

The parameters `from_rule` and `to_rule` configure the range of rule ids that are considered in the process.

## Ifttt Rule spider (by pages)

This spider crawls the pages of the recipe directory to extract the recipe pages.

**Class:** IftttPagesSpider

**Spider name:** ifttt_rule_pages

**Starting url:** https://ifttt.com/login/

**Spider args:**

  * username: the username credential.
  * password: the password for the given username.
  * max_page: the number of pages crawled.

#### Usage:

    scrapy crawl ifttt_rule_pages -a username=<username> -a password=<password>

    scrapy crawl ifttt_rule_pages -a username=<username> -a password=<password> -a max_page=100 -t csv -o ifttt_rules.com

This spider has to imitate the ajax requests made by the client in order to get the next recipes. Otherwise, the server always returns the same recipes.

