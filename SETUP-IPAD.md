# Blueprint 2027 on iPad: one-time setup

This copy of Blueprint has its own web address, so you can add it to your iPad Home Screen. It then opens full screen, with no Safari bar or Claude bar. It signs in to Google itself, so Drive sync and Google Calendar work here too. It shares the same Drive sync folder as the Claude version on your iPhone and Windows.

Setup takes about 10–15 minutes and is done once.

---

## Part 1: Create your own Google sign-in key (on a computer)

1. Go to **console.cloud.google.com** and sign in with the Google account you use for Drive and Calendar.
2. At the top, click the project picker, then **New project**. Name it `Blueprint 2027` and click **Create**. Make sure the new project is selected.
3. **Turn on the two Google APIs**
   - Open the menu, then **APIs & Services**, then **Library**.
   - Search for **Google Drive API** and click **Enable**.
   - Go back, search for **Google Calendar API** and click **Enable**.
4. **Set up the sign-in screen**
   - Open the menu, then **APIs & Services**, then **OAuth consent screen**. Newer layouts call this **Google Auth Platform**.
   - Click **Get started**.
   - App name: `Blueprint`. Support email: your email.
   - Audience: **External**.
   - Contact email: your email. Agree to the policy and click **Create**.
   - Go to **Audience**, then **Test users**, then **Add users**. Add your own Gmail address and click **Save**.
   - Leave the app in **Testing**. You don't need to publish it.
5. **Create the key (OAuth client)**
   - Go to **Clients**, then **Create client**.
   - Application type: **Web application**. Name: `Blueprint iPad`.
   - Under **Authorized JavaScript origins**, add: `https://josielmojica18-arch.github.io`
   - Under **Authorized redirect URIs**, add: `https://josielmojica18-arch.github.io/blueprint-2027/`. Keep the slash at the end.
   - Click **Create**, then copy the **Client ID**. It ends in `.apps.googleusercontent.com`.

The Client ID isn't a password. It only works from the two addresses you just listed.

## Part 2: Put Blueprint on your iPad Home Screen

1. On the iPad, open **Safari** and go to `https://josielmojica18-arch.github.io/blueprint-2027/`.
2. Tap **Share**, then **Add to Home Screen**, then **Add**.
3. Open **Blueprint** from the Home Screen icon. It opens full screen.
4. Tap **Sync off** at the top, or the app icon menu, then **Google Drive Sync**.
5. Paste your **Client ID** and tap **Save and sign in**.
6. Google shows a sign-in page.
   - It will say *"Google hasn't verified this app"*. That's expected, because it's your own private app. Tap **Continue**.
   - Allow access to **Drive** and **Calendar**.
7. You return to Blueprint, signed in. Choose **Use Drive copy** to load the data from your other devices.

## Good to know

- **Signing in again:** Google sign-ins in this kind of app last about an hour. When you open Blueprint after that, it briefly goes to Google and comes straight back. If Google needs you to tap something, the sync button shows **Sync issue**. Tap it, then tap **Sign in with Google**.
- **Your data:** everything stays on the iPad and in your own Google Drive. The web address only serves the app itself, never your data.
- **Updates:** when Blueprint is updated, the iPad picks up the new version the next time you open it while online.
- **Offline:** the app still opens without internet. It syncs again when you're back online.
- **Undo:** to remove access, go to **myaccount.google.com**, then **Security**, then **Third-party apps**, then **Blueprint**, then **Remove access**.
