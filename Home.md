Since Instagram limited its API, developers can get the data only from logged in pages. 
This bot can scrape links of posts from Instagram pages (**only open!**) and save them to `MongoDB` for future use. 

### How does it works?

From every page you can scrap only first 12 posts.

How can you do that:

   1. Get `html` of your page
   2. Match to data by this RegExp: `/<script type="text\/javascript">window\._sharedData = (.*)<\/script>/` (**More about it in [instApi.js file](https://github.com/ZangievM/instagram-scraper-bot/blob/master/instApi.js)**)
  
  But what the purpose of saving this data to database? As I said above, **we can scrap data only from open pages and only first 12 posts**.
  And here we have two problems:
  
   1. If user adds new posts to his page, we lost his previous ones
   2. If the user decides to close his profile we can no longer get the data at all
    
  But if data have been saved to database when we scrap it, this problems are almost solved.
  
 ### About bot working
 If you want to use this bot you need configure [config.js](https://github.com/ZangievM/instagram-scraper-bot/blob/master/config.js) file:
    
   1. Register your bot in [@BotFather](https://telegram.me/botfather)
   2. Get `token` of your bot and add it to [config.js](https://github.com/ZangievM/instagram-scraper-bot/blob/master/config.js)
   3. Add your `MongoDB` connection link to [config.js](https://github.com/ZangievM/instagram-scraper-bot/blob/master/config.js)
   4. Add links of Instagram pages that you want to observe
   
   **[config.js file:](https://github.com/ZangievM/instagram-scraper-bot/blob/master/config.js)**
   
   ```javascript
const telegramToken = '<your telegram token>'
const mongoUrl = '<your mongo connection link>'
   // your links that you need to observe
const links = [
    'https://www.instagram.com/marat__zangiev'
   ]
module.exports = {
    telegramToken,
    mongoUrl,
    links
    }
   ```
   
   **Bot updates links every 10 hours!**
   
   ```javascript
   setInterval(async () => {
  await updatePosts()
}, 36000000)
   ```
   ## Try to use this bot: [@iWebinarsBot](https://telegram.me/iWebinarsBot)

  ### Important! This bot working on free Heroku account, and if nobody use it, Heroku made it sleep.

  ###  If Bot not working and you want to checkout it, please write me in telegram: [zangievm](https://t.me/zangievm) :pray:


