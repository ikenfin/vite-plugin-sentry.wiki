This plugin provides several configuration options. 

Obviously you can configure all the settings using plugin options in `vite.config.js`, but there are another useful ways provided by `sentry-cli` you can use.

- [.sentryclirc](#sentryclirc)
- [Environment variables](#environment-variables)
- [Properties files](#properties-files)

## .sentryclirc

In `.sentryclirc` you can store your access tokens, org and other stuff in simple ini format. For details see the [sentry docs about config file](https://docs.sentry.io/product/cli/configuration/#configuration-file)

Unfortunately it seems that you can't have multiple .sentryclirc's and can't place them anywhere except project root.

![1](https://user-images.githubusercontent.com/1705564/206917745-a41b2436-9164-4a6b-881d-cdfee28d2a30.png)


## Environment variables

Sentry-cli support configuring by setting env variables, so you can simply pass sensitive data as env variable while building
[Environment variables](https://docs.sentry.io/product/cli/configuration/#configuration-values)

![env](https://user-images.githubusercontent.com/1705564/206918146-c461c6e1-7483-47f0-9efe-6a560a2cb92a.png)


## Properties files

The properties file is another way to configure sentry-cli. You can have multiple *.properties files and use one or another by setting `configFile` plugin option. [About properties files at sentry](https://docs.sentry.io/product/cli/configuration/#properties-files)

![3](https://user-images.githubusercontent.com/1705564/206917735-11dfd9a7-2747-4b37-adbd-184035ae7f38.png)

