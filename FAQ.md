## The bot says "You server is inaccessible!" but I can access it just fine. Why?

This happens because the bot can only access Plex Servers through URL's that are public. Server URL's should be a wan ip, or a custom domain set up to make your Plex server accessible. If you don't have a custom domain or don't want to set one up you may use your wan ip. This will look something like: `http://102.177.167.171:32400`. If you have a custom domain set up, it will look something like: `https://plex.yourdomain.com`. You cannot use local ips such as `http://192.168.0.25:32400` or else the bot will not be able to access it. For more information go [here](https://support.plex.tv/articles/200289506-remote-access/).

## I don't want just anyone to join my session. What do I do?

The best solution is to make a private channel with everyone that you are okay with joining the session. You could also host it using Plex, and get everyones emails that you want to add. Other than that, Mazi was made to be open to anybody to join, to remove the restriction of needing to hand out your email to everyone you want to join, so other than those 2 options, there is not really anything you can do.

## Do I have to link both my Discord and Plex to join a session?

Yes. It is required. Please read the [Mazi Privacy Policy](https://github.com/Wamy-Dev/Mazi/wiki/Privacy-Policy) for more information.

## The bot isn't responding to my commands!

There are a few possibilities for this. First, please check the [Mazi Bot status page](https://bot.mazi.pw) to see if the bot is up or not. If that doesn't work, please check [my project uptime page](https://status.homeonacloud.com) to see if my servers are down. If they are, then please make sure your Discord account has a profile picture attached to it (other than the default discord icon). This actually is required as the embeds need it to send a message. If all of those things don't solve the problem, please make an issue, or contact me.