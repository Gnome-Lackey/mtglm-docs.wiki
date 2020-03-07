Welcome! So you're looking for a "free" magic the gathering league manager, huh? Well you've come to the right place. Don't worry about the quotes around free, you don't have to pay anything to get all the parts to this app. Everything is open source. However, depending upon how many players you have accessing the league manager, on a daily basis, will determine the bill you get from AWS. Don't worry I'll go through how to build everything. It's really easy. Just some light reading and a few lines in the terminal and your there. 

However I know the terminal will scare people, but this app is free, so it shouldn't surprise you that some assembly is required. Albeit as it may, if it does, well then maybe you should just drop off here...



...You stayed! Yay! Let's get started.

## Application Architecture

The application is split up in to four different parts: the infrastructure project, the web/FE, the API/BE (which is a collection of micro services), and the service SDK. These four domains work together so they'll need to be built, and deployed together. Don't worry, I've got some code to do most of the heavy lifting for you. You can find all the repositories with the appropriate code below.

- *Infrastructure*
  - [mtglm-infrastructure](https://github.com/Gnome-Lackey/mtglm-infrastructure)
- *Web*
  - [mtglm-web](https://github.com/Gnome-Lackey/mtglm-web)
- *API (Microservices)*
  - [mtglm-service-auth](https://github.com/Gnome-Lackey/mtglm-service-auth)
  - [mtglm-service-match](https://github.com/Gnome-Lackey/mtglm-service-match)
  - [mtglm-service-player](https://github.com/Gnome-Lackey/mtglm-service-player)
  - [mtglm-service-season](https://github.com/Gnome-Lackey/mtglm-service-season)
- *Service SDK*
  - [mtglm-service-sdk](https://github.com/Gnome-Lackey/mtglm-service-sdk)

## Cloning the Repos

To clone the repos to your computer go to each of the above links, and do the following:

1) Click on the big green button:

![clone button](https://i.imgur.com/evDUdUR.png)

2) Click the `copy link` at the end of the url input. This is for SSH, if you don't want to use SSH click on the link above it that says `Use HTTPS` and then click the `copy link` at the end of the new input.

![clone modal](https://i.imgur.com/dAnJDvu.png)

3) Then in a terminal of your choosing, navigate to a folder you want the code to be copied to, and run `git clone [link copied]`.

4) Enjoy!

> NOTE: Since you'll be cloning all the repos, feel free to make as many changes as you'd like. It's yours once you've cloned it!
