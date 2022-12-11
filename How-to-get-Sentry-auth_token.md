Plugin require the `auth token` to work. You can create one in the sentry web interface.

Click on your user name at the top left corner to open popup menu, then choose "API keys"

![Снимок экрана от 2022-12-11 21-46-38](https://user-images.githubusercontent.com/1705564/206920520-81c98ae6-7992-45fe-9da6-72cf91b6861e.png)

Then click on "Create new token" button. Next step is selecting the "scopes".

Unselect all selected scopes and pick only **"project:releases"** option. If you want to use Sentry Git integration (`setCommits` plugin option) to send commits, also check **"org:read"** scope
 
![Example of created API tokens](https://user-images.githubusercontent.com/1705564/206920679-5f1676b3-c255-4012-bd1e-d1f433b211ea.png)

Copy provided token and use it to [configure sentry](https://github.com/ikenfin/vite-plugin-sentry/wiki/Different-ways-to-setup-Sentry)