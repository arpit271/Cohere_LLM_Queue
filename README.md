# Handling API Rate Limit with Queue System

## Question

My invoke function gets around 100 calls per minute, but my Cohere API plan only allows 10 calls per minute.  
I can’t reject requests because other parts of the system depend on them.  
How should I handle this overload while staying within the API limit?

---

## Answer

I would not send all requests directly to Cohere. Instead, I would store all incoming requests in a queue and process them slowly in order.

Then I would add a limit in my system so that only 10 requests per minute go to the Cohere API. The rest of the requests will wait in the queue and get processed in the next minutes.

This way, I don’t reject anything, I just control the speed of processing so I stay within the API limit.

---

## Pseudo Code

```bash
create a queue for incoming requests 
create a list to track API call timestamps 

function invoke(request): 
    add request to queue

    while queue is not empty:
        if API calls in last 1 minute < 10:
            take request from queue
            call Cohere API
            store current time in timestamp list
            return response
        else:
            wait for some time (sleep)
```