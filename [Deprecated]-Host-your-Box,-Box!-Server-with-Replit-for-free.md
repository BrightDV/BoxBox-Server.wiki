# Important
Since the beginning of 2024, Replit stopped all free hostings, adding instead a paid deployment service. See [this post](https://ask.replit.com/t/replit-suspends-free-host-for-repls-starting-from-01-01-2024/71771).
Therefore, the following method is deprecated and should not work anymore :/
### If you want to host it for free, see the [deployment guide with Netlify](https://github.com/BrightDV/BoxBox-Server/wiki/Host-your-Box,-Box!-Server-with-Netlify-for-free) instead.

## Host your Box, Box! Server with Replit for free
> The following guide is to set up a server without any fee and forever (or at least, a lot of time).

- Go to [Replit](https://replit.com) and log in. If you don't have an account yet, you can create one with a disposable email.
- Go to [my REPL](https://replit.com/@BrightDV/boxbox-server) and click on "Fork it" (top right corner).
- Click on the big green button at the top named "Run".
- A kind of webview should appear on the right. You can copy the URL to your clipboard for the next steps.
![image](https://github.com/BrightDV/BoxBox-Server/assets/92821484/d09b88e8-377b-4f5d-ab9b-811be0bf9c93)

Now, your server is running. However, it will stop if there is no traffic for 1 hour or more.
To keep alive your server, you can use a tool like [UptimeRobot](https://uptimerobot.com/). It will often ping the server, so the server will not go offline or, at least, less often.

To setup a monitor:
- Go to [UptimeRobot](https://uptimerobot.com/) and create an account with a disposable email.
- Once logged in, click on "Add new monitor" (green button on the left).
- Set the settings as of below:

![image](https://github.com/BrightDV/BoxBox-Server/assets/92821484/671d3ec5-4828-40c5-94af-e4d4aba5a919)

You can add a name if you want.
- Past the URL of your server that you copied before and add at the end of the URL: `/keepAlive`. I created this route, so you can know when the server is pinged and avoid requesting too many resources.
- Click on save monitor two times.

Well done! Now, you can use your Box, Box! Server with your Box, Box! app!
