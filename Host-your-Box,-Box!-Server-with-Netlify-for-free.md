## Host your Box, Box! Server with Netlify for free
> The following guide is to set up a server without any fee. 
Compared to Replit hosting, the performances are better.

- Go to [Netlify](https://netlify.com) and create an account.
For the following steps, I used `Login with GitHub` for a faster deployment.
- [Fork](https://github.com/BrightDV/BoxBox-Server/fork) this repo. You must **fork all the branches**. (Unselect `Copy the master branch only`).
- Back on your Netlify console, click on `Add new site` and then on `Import an existing project`.

![image](https://github.com/BrightDV/BoxBox-Server/assets/92821484/ba3b4d10-c3fa-4f19-83e0-62a57ab7c06d)
- Click on `Deploy from GitHub`. If you are prompted for authorizations, allow access only to your fork.
- Select your fork of this repo.
- Select the `netlify` branch under `Branch to deploy`.

![image](https://github.com/BrightDV/BoxBox-Server/assets/92821484/385f25f7-d836-47b1-a8d0-28649f5b570d)

If it is correctly set, the build settings should appear.
- Click on `Deploy BoxBox-Server` at the bottom.
- Your server will start shortly. Copy the URL at the top, and you can use it with the frontend. **You need to add `/api` at the end of the URL when adding it to the frontend.**

Well done! Now, you can use your Box, Box! Server with your Box, Box! app!