# Welcome to the Short.ly wiki!
##  Subjective Part

###  Questions


### 1. What properties should a shortened URL possess, and what architectural decisions or algorithms would you devise to guarantee those properties?

(i)- A shortened url should be hosted at a short domain like `bit.ly`

(ii)- A short encoded string that can be decoded to some unique identification which can be matched to the original URL.

(iii)- The shortened url must be a valid URL

In our case I have designed an algorithm that uses `base-58` to encode a unique Integer ID which is incremented sequentially on each new URL being saved. This encoded string becomes a shortened URL.

### 2. What do you feel are the limitations or vulnerabilities of your submitted solution?
Our system doesn’t cater for the deleted slots, if a url is deleted the sequentially updated ID will not come back and fill that slot.
For this we can implement a short solution that will check whether or not we have some unfilled slots, this can be done by putting a flag like `deleted: true` on the document that is deleted and then we can simply get the first deleted document and update it with new URL before actually incrementing the sequential counter.

As for vulnerabilities, people can redirect users to unwanted websites by masking behind our url shortner.

### 3. We would like to allow the users to specify an expiration period for the generated URL? How will you accommodate this feature into your solution?

We can simply add a new field in our UrlSchema like `expires_at: Date` which will be set to the date/time of the url expiry and we can implement a simple server side check that will not redirect users to the original url if the duration between `expires_at` is reached. This will also set a `deleted` flag which will help refilling this slot for later use.

### 4. We would like to give user a real-time dashboard against each URL generated, which they can use to monitor analytics regarding the usage of that generated URL? What sort of architecture would you propose we implement to do that?
 
For each shortened URL document we will create a new Analytics document as well. That will contain
```javascript
{
"shortUrlId": "integer id of the short url",
"views": "Integer that will be incremented on each use of the shortened URL",
"users_information": "this can be an array of objects that will contain user information per visit, like IP address, User-agent (browser, OS), location (from IP)"
}
```
On each visit of the shortened url we will increment the `views` field, and push user information the `users_information` field. This will help us keep track of the shortened urls and we can display that information on a dashboard.

### 5. We would like to prevent abuse of the service by making sure that only human users can submit URLs to be shortened (as opposed to spam bots and  scripts). But we would also like to let other applications (e.g. Slack and Skype etc.) use our service. How do you propose we go about doing that?


We can prevent scripts or bots using captcha but not showing it first, after multiple (n-number) of attempts from a same machine or same IP we can show the user captcha on the front end.

To provide an api we can implement authorisation tokens which will be given to the services and then they can use their tokens and make huge number of requests per second.
