
##### Table of Contents  
[Application Architecture](#arch)

# Getting Started

Welcome! So you're looking for a "free" magic the gathering league manager, huh? Well you've come to the right place. Don't worry about the quotes around free, you don't have to pay anything to get all the parts to this app since everything is open source. However, depending upon how many players you have accessing the league manager, on a daily basis, will determine the bill you get from AWS. Yes, you will be using AWS. If that scares you, don't worry I'll go through how to build everything. This is app is free, so is shouldn't surprise you that some assembly is required. Albeit as it may, if it does, well then maybe you should just drop off here...

...You stayed! Yay! Let's get started.

<a name="arch"/>

## Application Architecture

The application is split up in to 3 different parts:

- Web
  - [mtglm-web](https://github.com/Gnome-Lackey/mtglm-web)
- Microservices
  - [mtglm-service-auth](https://github.com/Gnome-Lackey/mtglm-service-auth)
  - [mtglm-service-match](https://github.com/Gnome-Lackey/mtglm-service-match)
  - [mtglm-service-player](https://github.com/Gnome-Lackey/mtglm-service-player)
  - [mtglm-service-season](https://github.com/Gnome-Lackey/mtglm-service-season)
- Service SDK
  - [mtglm-service-sdk](https://github.com/Gnome-Lackey/mtglm-service-sdk)

All three parts will need to be built and deployed in AWS (I'll go over that later, I promise you). That being said, since this is all open source, feel free to clone the repos and make as many changes as you'd like. It's yours once you've cloned it!