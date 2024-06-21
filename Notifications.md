I wrote `deploy.py` before `acme.sh` had any sort of notification capabilities in it, so it was necessary for me to build it all myself. The only thing I have that it doesn't is support for Home Assistant webhooks. At the bottom of the page will be how to do multiple notification sources.

## Home Assistant
For this part, it is assumed that the webhook responsible for sending notifications is already set up in Home Assistant itself. All we will be doing is configuring `acme.sh` to call our `notify.py` script, which handles pushing the notification. This could probably even be done in a simple shell script.

Make sure to set `url` and `webhook` under `ha` in your `deploy.yml` to the values that are appropriate for your Home Assistant instance. If your Home Assistant is available at `assist.example.com`, then you would use that for the `url` value. The `webhook` is the *name* you gave the webhook in the Home Assistant settings, not the full URL.

Edit the file `~/.acme.sh/account.conf` and find the section labeled `NOTIFY_HOOK`. If it doesn't exist, add it to the bottom of the page. Change it or add it to include the following:
```bash
NOTIFY_HOOK="homeassistant"
```

For this next part, we are assuming that the `notify.py` file is in `/home/acme/notify.py`. Change this to suit your needs. Create a file called `homeassistant.sh` in `~/.acme.sh/notify` and put the following in it:
```bash
homeassistant_send() {
    python /home/acme/notify.py "$@"
}
```
Make sure the file is executable by running `chmod u+x ~/.acme.sh/notify/homeassistant.sh`. It may not have to be, but just in case!

## Discord
Make sure you have the URL to your Discord webhook for the channel you want the notification sent to. This is technically not a feature of `deploy.py`, it is built-in to `acme.sh`, but it will be useful to know for later, if you want multiple notification sources.

Edit the file `~/.acme.sh/account.conf` and find the section labeled `NOTIFY_HOOK`. If it doesn't exist, add it to the bottom of the page. Change it or add it to include the following:
```bash
NOTIFY_HOOK="discord"
```
Modify the file `~/.acme.sh/notify/discord.sh` and set the value for `DISCORD_WEBHOOK_URL` to the URL to your webhook. Make sure the line does not begin with a # or it will not work. It might not hurt to run `chmod u+x ~/.acme.sh/notify/discord.sh` as well.

## Multiple Notification Sources
For this example, we will set up Home Assistant and Discord notifications. 

Modify `~/.acme.sh/account.conf` and set NOTIFY_HOOK:
```bash
NOTIFY_HOOK="multiple"
```
Just like the Home Assistant example above, we are assuming the `notify.py` file is in `/home/acme`, so modify the below code to your needs. Create the file `~/.acme.sh/notify/multiple.sh` and add:
```bash
multiple_send() {
    /home/acme/.acme.sh/notify/discord.sh "$@"
    python /home/acme/notify.py "$@"

```
Follow the directions in the Discord section above for setting the webhook URL.