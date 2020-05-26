  * Kayacan Vesek
  * Emre Hoşer
  * **M. Zeynep Çayırçimen**: I implemented [searchtrendforproduct](https://github.com/bounswe/bounswe2020group5/blob/master/practice-app/back-end/routes/searchtrendforproduct.js) endpoint. It takes 1 query parameter that is product name. It returns last 100 tweets related to this product. To be able to calculate the popularity, time difference between 1st and 100th tweets is calculated. Based on time difference, average number of tweets posted within 24 hour is estimated and returned to user. Our API determines a product's popularity in this way.
  * Volkan Bulca
  * **Mısra Yavuz**: I implemented [filter_user_tweets](https://github.com/bounswe/bounswe2020group5/blob/master/practice-app/back-end/routes/filter_user_tweets.js)  endpoint. It takes 3 query parameters: user, mentioned and count. **count** is for the number of tweets wanted, **user** is Twitter username of whom tweets will be searched and **mentioned** is Twitter username of the vendor. The functionality of this API, that is why it is useful for our platform, is to get evaluations and complaints of the vendors we have on our platform by specific people(mainly critics, magazines and etc.). 

  * **Sertay Akpınar**: I implemented [showfollowers](https://github.com/bounswe/bounswe2020group5/blob/master/practice-app/back-end/routes/showfollowers.js) endpoint. It takes 1 query parameter which is screen name. Screen name is the Twitter user name. The user can be a customer, vendor or even an e-commerce platform. Popularity is one of the ways to impress people and undoubtedly, number of twitter followers is one of the things that determines popularity. My goal was to show the popularity of each user by returning the number of twitter followers. Basically, my API accessed the user’s data and returns the follower count value of the data.
  * İsmet Sarı 
  * Muhammed Halas
  * Yaşar Selçuk Çalışkan
  * M. Emre Demir