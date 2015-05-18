#Below are the final steps of the Final Milestone

#Pivotal Tracker [https://www.pivotaltracker.com/n/projects/1283270](https://www.pivotaltracker.com/n/projects/1283270)

# Automated Build Process

#CI

![Travis CI](https://workablehr.s3.amazonaws.com/uploads/account/logo/11901/large_Mascot-fullcolor-png.png)

We used Travis CI on Instafish for Continuous Integration. We had a lot of difficulties at first setting it up with phpunit - an industry-standard php testing framework. After some tinkering, it finally clinked to us what Travis was actually doing. Every time someone would request a pull, or the master codebase would be updated, Travis would launch up a barebones, virgin Linux machine to test the build against. We learned that Travis crawled through the .travis file to install the machine with certain dependencies like Composer or Bower before it actually ran the build. Through this, we were able to set up CI. 

#Configuration Management