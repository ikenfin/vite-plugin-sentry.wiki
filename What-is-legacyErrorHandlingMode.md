Version 1.2.0 present some breaking changes (see discussion here - https://github.com/ikenfin/vite-plugin-sentry/issues/1).

Earlier when sentry was throwing errors, they are just was printed as warnings, so the build process was always ok, even if sourcemaps was not uploaded to sentry.

Let's look at this example:

![Снимок экрана от 2023-04-07 00-26-50](https://user-images.githubusercontent.com/1705564/230487300-eea3ef4b-59f5-48c5-931e-0aaf9778c30b.png)

As you can see - even if we got upload error - next command was executed.

From 1.2.0 we have changed sentry error handling, from now all uploading errors stops the build process, so vite sets return code to 1.

So now any uploading error by default will broke vite process:

![Снимок экрана от 2023-04-07 00-28-27](https://user-images.githubusercontent.com/1705564/230487891-aec983e2-11dd-475a-abea-8931e37e6af2.png)

If you want to use legacy error handling mode - just pass `legacyErrorHandlingMode: true` to plugin options at your vite.config.js:

```js
// ... other vite config
plugins: [
  viteSentryPlugin({
    // ... other options
    legacyErrorHandlingModel: true
  })
]
```