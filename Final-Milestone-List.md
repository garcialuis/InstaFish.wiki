#Below are the final steps of the Final Milestone

#Pivotal Tracker [https://www.pivotaltracker.com/n/projects/1283270](https://www.pivotaltracker.com/n/projects/1283270)

# Automated Build Process
![php and maven](http://www.php-maven.org/images/logo2.png)

We attempted to integrate php Maven since most of the team had already become familiar with Maven for Java as an automated build tool. Unfortunately we were not able to get it up and running. We're not sure if one the issues came from the servers that Maven would hit when running the .xml file. A quick visit to the server in question returned a 500 error. 

#CI

![Travis CI](https://workablehr.s3.amazonaws.com/uploads/account/logo/11901/large_Mascot-fullcolor-png.png)

We used Travis CI on Instafish for Continuous Integration. We had a lot of difficulties at first setting it up with phpunit - an industry-standard php testing framework. After some tinkering, it finally clinked to us what Travis was actually doing. Every time someone would request a pull, or the master codebase would be updated, Travis would launch up a barebones, virgin Linux machine to test the build against. We learned that Travis crawled through the .travis file to install the machine with certain dependencies like Composer or Bower before it actually ran the build. Through this, we were able to set up CI. 

#Configuration Management
![Digital Ocean](https://danielgroves.net/assets/images/blog/2013-05-23-ninty-nine-days-on-digital-ocean/digitalocean-logo.png)

Our in house configuration manager did some heavy research to determine what hosting service would hold our production environment of Instafish. Main contenders included Amazon Web Services, Heroku and Digital Ocean. In the end, he chose Digital Ocean. Easy to get a server from them and completely barebones enough for one to completely and freely tinker with. Our config manager set up the LAMP stack on the server as well as all the credentials needed on personal IDE's to connect remotely. The manager also configured any server specific dependencies as needed; for example, our local dev LAMP stack already came with the most popular php modules. Our manager had to tweak the production php instance to unlock all the modules that Instafish relied on!