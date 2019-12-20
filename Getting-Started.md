# Getting Started

##### Table of Contents  
* [Application Architecture](#arch)  
  * [Web Architecture](#webarch)
    * [Dependencies](#webdeps)
    * [Folder Structure](#webdirs)
    * [Commands](#webcmds)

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

<a name="webarch"/>

### Web

<a name="webdeps"/>

#### Dependencies

The main components for the web are: [TypeScript](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html), [react v16](https://reactjs.org/), [react router v4](https://reacttraining.com/react-router/web), and [redux](https://redux.js.org/introduction/getting-started). If you don't know what any of these are check out the linked docs, they're great.

Additionally, we use nifty tools like [moment.js](https://momentjs.com/docs/) for dates, [query-string](https://github.com/sindresorhus/query-string#readme) for handling query strings in service requests, and [classnames](https://github.com/JedWatson/classnames) for conditionally building out classes for HTML elements.

When running the app locally we use [webpack v4](https://webpack.js.org/concepts/) for bundling the application, [webpack-dev-server](https://webpack.js.org/configuration/dev-server/) for serving it (_hot_) on localhost:8080, [debounce](https://github.com/component/debounce#readme) for managing the number of requests a component can make in a given time, and [mockserver](https://github.com/namshi/mockserver) for mocking out any service requests made by the FE.

We are using commit hooks. Meaning, when you to commit and push changes to the code we will run [eslint](https://eslint.org/docs/user-guide/getting-started) and the TypeScript build command to make sure the code you wrote isn't broken. You'll thank us later, trust me, but if you like the wild west then you can turn this off by removing the `pre-commit` block from our `package.json` file in the root directory.

Lastly, we use the `serverless.yml` and `buildspec.yml` files in the root of the application to deploy it to AWS. We'll cover the details of these files later on.

<a name="webdirs"/>

#### Folder Structure

```
public/
  index.html
  manifest.json
server/
  mocks/
    [paths/to/mocked/services]
  index.js
src/
  assets/
  components/
  constants/
  mappers/
  models/
  redux/
  services/
  setup/
  styles/
  utils/
  index.tsx
  serviceWorker.ts
webpack/
  webpack.config.base.js
  webpack.config.[env].js
serverless.yml
buildspec.yml
```

<a name="webcmds"/>

#### Commands

If you want to quickly see a list of commands that you can run for the web code just take a look at the `package.json` file in the root directory. You'll find all the possible commands under the `scripts` block.

##### Run Build

```
yarn build
```

This command will run `TypeScript build` on the src directory, and output all the files in to a `build` directory. This command is primarily run to make sure the code isn't broken, and to transpile the code for when you deploy the application to your AWS S3 bucket.

##### Run Linters

```
yarn lint
```

This command will run all linters on the code. This is used too make sure that there are no general JavaScript, TypeScript, and/or React issues in the code. This command is run when committing, and building the code.

##### Run Web Code

```
yarn start:web
```

This command will run `webpack` and `webpack-dev-server`, using the hot reload functionality, and serve the site on `localhost:8080`. What that means for you is as you change the code locally you should see the website change at `localhost:8080`.

Additionally, if you have the `redux extension` for Chrome (which we recommend) you should be able to see all the state changes and updates since we setup the extension in our code for `local` and `dev` environments.

##### Run Mock Server

```
yarn start:server
```

This command will run the mock server. The server will run on `localhost:9001`. Any requests made by the website, that are covered by the `mockserver` code, will be intercepted and handled.

> NOTE: You will need to run both `yarn start:web` and `yarn start:server` in order for the application to run locally.