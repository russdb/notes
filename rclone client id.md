---
tags:
  - rclone
  - backup
  - pc-update
see also: https://rclone.org/drive/#making-your-own-client-id
---
It clones faster with gdrive if you make a client id


## Making your own client_id

When you use rclone with Google drive in its default configuration you are using rclone's client_id. This is shared between all the rclone users.

**This shared client_id is being retired and will stop working during 2026.** To avoid interruption you must create and use your own client_id, so creating one is now required rather than merely recommended. New remotes created with `rclone config` will warn you if you leave the client_id blank.

If your remote uses the `drive.file` [scope](https://rclone.org/drive/#scopes), files created with your previous client_id will not be visible after you switch. To access them, set your new client_id with the `drive` scope and keep using that scope (note this gives rclone access to all your files). This also re-authorizes rclone:

```console
rclone config update remote client_id YOUR_ID client_secret YOUR_SECRET scope drive
```

Using your own client_id has other benefits too. There is a global rate limit on the number of queries per second that each client_id can do set by Google. If you have multiple services running, it is recommended to use an API key for each service. The default Google quota is 10 transactions per second so it is recommended to stay under that number as if you use more than that, it will cause rclone to rate limit and make things slower.

Here is how to create your own Google Drive client ID for rclone:

1. Log into the [Google API Console](https://console.developers.google.com/) with your Google account. It doesn't matter what Google account you use. (It need not be the same account as the Google Drive you want to access)
    
2. Select a project or create a new project.
    
3. Under "ENABLE APIS AND SERVICES" search for "Drive", and enable the "Google Drive API".
    
4. Click "Credentials" in the left-side panel (not "Create credentials", which opens the wizard).
    
5. If you already configured an "Oauth Consent Screen", then skip to the next step; if not, click on "CONFIGURE CONSENT SCREEN" button (near the top right corner of the right panel), then click "Get started". On the next screen, enter an "Application name" ("rclone" is OK); enter "User Support Email" (your own email is OK); Next, under Audience select "External". Next enter your own contact information, agree to terms and click "Create". You should now see rclone (or your project name) in a box in the top left of the screen.
    
    (PS: if you are a GSuite user, you could also select "Internal" instead of "External" above, but this will restrict API use to Google Workspace users in your organisation).
    
    You will also have to add [some scopes](https://developers.google.com/drive/api/guides/api-specific-auth), including
    
    - `https://www.googleapis.com/auth/docs`
    - `https://www.googleapis.com/auth/drive` in order to be able to edit, create and delete files with RClone.
    - `https://www.googleapis.com/auth/drive.metadata.readonly` which you may also want to add.
    
    To do this, click Data Access on the left side panel, click "add or remove scopes" and select the three above and press update or go to the "Manually add scopes" text box (scroll down) and enter "https://www.googleapis.com/auth/docs,https://www.googleapis.com/auth/drive,https://www.googleapis.com/auth/drive.metadata.readonly", press add to table then update.
    
    You should now see the three scopes on your Data access page. Now press save at the bottom!
    
6. After adding scopes, click Audience. Scroll down and click "+ Add users". Add yourself as a test user and press save.
    
7. Go to Overview on the left panel, click "Create OAuth client". Choose an application type of "Desktop app" and click "Create". (the default name is fine)
    
8. It will show you a client ID and client secret. Make a note of these. (If you selected "External" at Step 5 continue to Step 9. If you chose "Internal" you don't need to publish and can skip straight to Step 10 but your destination drive must be part of the same Google Workspace.)
    
9. Go to "Audience" and then click "PUBLISH APP" button and confirm. Add yourself as a test user if you haven't already.
    
    (If the "PUBLISH APP" button is greyed out, Google now requires a homepage URL and a privacy policy URL before publishing, even for a personal single-user app. Go to "Branding" in the left panel, fill in "Application home page" and "Application privacy policy link" - a free GitHub Pages site is fine for these if you don't have a domain of your own - then "Authorized domains" with the domain you used, and click Save. Return to "Audience" and the "PUBLISH APP" button should now be available.)
    
10. Provide the noted client ID and client secret to rclone.
    
11. Run the web-based authorization flow from within `rclone config`, by answering "Y" when it asks "Token already configured - replace it?".
    

Be aware that, due to the "enhanced security" recently introduced by Google, you are theoretically expected to "submit your app for verification" and then wait a few weeks(!) for their response; in practice, you can go right ahead and use the client ID and client secret with rclone, the only issue will be a very scary confirmation screen shown when you connect via your browser for rclone to be able to get its token-id (but as this only happens during the remote configuration, it's not such a big deal). Keeping the application in "Testing" will work as well, but the limitation is that any grants will expire after a week, which can be annoying to refresh constantly. If, for whatever reason, a short grant time is not a problem, then keeping the application in testing mode would also be sufficient.

In most cases verification is not actually required. Google [exempts a number of app categories](https://support.google.com/cloud/answer/13464323) from mandatory verification, including:

- **Personal Use apps**: if the app is for your personal use (fewer than 100 users), you and your limited number of users can keep using it without verification - you will just need to click through the "unverified app" warning screen during sign-in. Verification is only required if you want to grow your user base beyond 100 users.
- **Development/Testing/Staging apps**: apps in development, testing or staging mode are not subject to verification (but are limited to the 100-user cap and the unverified-app warning until verified).

So for typical personal rclone use you can leave the app unverified, accept the warning screen, and publish it (rather than leaving it in "Testing") to avoid the weekly grant expiry described above.

(Thanks to @balazer on github for these instructions.)

Sometimes, creation of an OAuth consent in Google API Console fails due to an error message "The request failed because changes to one of the field of the resource is not supported". As a convenient workaround, the necessary Google Drive API key can be created on the [Python Quickstart](https://developers.google.com/drive/api/v3/quickstart/python) page. Just push the Enable the Drive API button to receive the Client ID and Secret. Note that it will automatically create a new project in the API Console.
