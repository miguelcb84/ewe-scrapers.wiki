# Ifttt spiders

Two Ifttt spiders have been developed a channel spider and a recipe spider. 
These are described here.

## Ifttt channel spider

This spider crawls ifttt and extracts all information of all channels 
linked in the channel index page (/channels).
        
This spider requires no authentication.
        
This is a complex crawler that extracts information from different pages:
        
* First, from channels-index-page (/channels) the links of the 
  channel pages as well as the category of each of them is extracted.
* Second, from the channel page, the rest of the information about the 
  channel is extracted, and also, the links to the relted triggers and 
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
   the requested url. This, constructs a Event/Action item that is 
   given to the channel loader (from the meta). The next request is 
   popped from the list, and steps 2 and 3 are repeated until the 
   sequence is empty. Helper method `_dispatch_request` is in charge of
   handling the sequences.
