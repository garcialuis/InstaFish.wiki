#Unit testing
![Python](https://www.python.org/static/community_logos/python-logo-master-v3-TM-flattened.png)

We attempted to use the popular phpUnit to directly test our build. However, there was a lot of overhead and not enough time to actually sit down and learn the object-oriented design of phpunit. The heart of Instafish lies in the API endpoints constructed by our lead engineer to insert, update and retrieve records from our MySQL instance. To partially automate the process, our engineer procured a nice little Python script to hit the endpoints and make sure the json retrieved was the correct format with the right information. 


#Blackbox testing
![Selenium](http://www.seleniumhq.org/images/big-logo.png)

One of the things that we did not have time to implement was Selenium, an overall product with a Python library that can be used to automate UI testing. We planned to use Selenium as a sort of Blackbox testing by giving the tester a list of expected outputs with inputs and having them use a user-input driven script with Selenium to test the various wireframes of Instafish. 

We would have also used good old manual QA to test the simple UI of Instafish by documenting each use case on the word doc. 