1. Create a new GitHub repository
2. Clone repo via HTTPS or SSH

   e.g. `$> git clone https://github.com/dasilvacontin/dead-reckoning-test.git`)

3. Go into the cloned folder/repo
4. Do `npm init` or whatever
5. Go to https://heroku.com and sign up / log in
6. Create new Heroku app
7. In the 'Deploy' tab, connect to GitHub, select your repo, select your branch, and activate Automatic Deploys.
8. In the 'Settings' tab, edit the config vars and set `NPM_CONFIG_PRODUCTION` to `false`.