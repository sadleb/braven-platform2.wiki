TODO: add to this page

# Sign out of Platform
If you're getting permission denied errors on platform.braven.org or platformweb, try hitting the force-logout URL and logging in again. On platformweb, that's `https://platformweb/cas/logout`.

# Less typing

## Shell tricks
<details><summary>Execute a shell command again</summary>

`Ctrl-R` does a backwards search of your shell history.

E.g. hit `Ctrl-R` and then type `highlander`. It will show the most recent shell command with `highlander` in it, like this for example: `heroku run --size=standard-2x console -a braven-platform-highlander` to connect to the prod Rails console. Keep hitting `Ctrl-R` and it will keep going further back. Hit `Enter` to run it or the `down arrow` to put it back on the command line so you can edit it.
</details>

## Aliases
Here are some of my most commonly used aliases that let me do common dev things with less typing. Drop these in your `~/.bash_profile` or `~/.zshrc` and restart the shell.

<details><summary>Managing the app</summary>

E.g. with the below in place, I just type `devrs` to restart the app, `devdb` to connect to the database, `devc` to open the Rails console, etc

```
### Restart the app
alias devrs='docker-compose down; docker-compose up -d'
### Rebuild the container
alias devrb='./docker-compose/scripts/rebuild.sh'
### Connect to the database
alias devdb='docker-compose exec platformdb psql -U user platform_development'
### Open the Rails console
alias devc='docker-compose exec platformweb bundle exec rails console'
### Connect to the shell inside the container
alias devs='docker-compose exec platformweb /bin/bash'
### Show the app logs (excluding redis)
alias devl='docker-compose logs -f | grep -Ev "redis-persistent"'
### Run the tests. Note that you can append a specific test to run. E.g. run tests for one controller
### devt spec/controllers/the_controller_spec.rb
### Note: this filters out annoying messages when running the test suite
devt() {
    # Note: $1 $2 $3 just passes through up to 3 of the args after this is called. E.g. devt spec_name.rb --example 'some_test'
    docker-compose exec platformweb bundle exec rspec $1 $2 $3 | grep -Ev "Libhoney::TransmissionClient|Killing session flusher|Shutting down background worker"
}
```
</details>

<details><summary>Finding stuff</summary>

When I don't know which file something is in, I frequently just grep for a string I know should be in there to find it. This `cgrep` alias excludes a bunch of noise when doing that. E.g. `cgrep "some string i'm looking for"`
```
### grep code only. 
alias cgrep='grep -R --exclude "*tmp*" --exclude "*.swp" --exclude "*log*" --exclude "*/packs-test/*" --exclude "*node_modules*" --exclude "*/public/assets/*" --exclude "*/public/packs/*" --exclude "*/coverage/*" --exclude "*layout/dashboard.html" --exclude "*app/assets/fonts/*"'
```
</details>

<details><summary>Git</summary>

```
alias gs='git status'
alias gsf='git status -s | cut -c4-'              # Only show changed filenames ready to commit
alias gl='git log'
alias gd='git diff'
alias gdw='git diff -w'                           # Ignore whitespace
alias gdc='git diff --cached'                     # Show diff of changes that I'm about to commit
alias gdf='git diff --name-only HEAD..main'       # Only show changed filenames in the branch
alias ga='git add'
alias gc='git commit -v'
alias grs='git reset --soft HEAD~1'               # Undo the last commit but keep the local changes
alias gsh='git show'                              # Show the last commit
alias gshs='git show --name-status'               # Show a commit summary
alias gshf='git show --pretty="" --name-only'     # Show the files changed for a commit.
alias ggrep='git diff main..HEAD | grep -v "^-" | grep -C 4 ' # search current PR for a string. E.g. ggrep "TODO"
```
</details>

# Managing test users
See [Test & Demo Accounts](Test-&-Demo-Accounts)

# Seeing if Heroku Connect is working
Open the rails console and make sure `HerokuConnect::Contact.first` returns something. For more troubleshooting hints see [Heroku Connect Troubleshooting](Salesforce#troubleshooting)

TODO: 
Things to try when development environment isn’t working properly:
- Restart container for Platform
- Restart container for nginx
- Check the console for errors
- Make sure ngrok is running

# Noisy logs

By default, there's a Sidekiq job that runs HerokuConnect sync code, and reports on every line of SQL it runs, which can be very noisy. To disable it, edit your `.env` and add:

    SIDEKIQ_SCHEDULER_ENABLED=false

Then restart your container for that to take effect.

## Finding Information
If you are looking on information on something here are good places to search:
1. Search the Wiki / Github commits / comments in the code
2. Search Google Drive (you can do a general search or look in the shared drives in "Systems" folder and then in the "Dept - Engineering" folder)
3. Search Asana
4. Search Slack 

## Common Errors
1. 502 Bad Gateway
* This is a common error I see in my development environment, you will often see it when platformweb is still starting up
* If I just started up the Platformweb container, first I will check my docker logs with the command `docker-compose logs -f` (or `devl` if you set up your alias commands) and check to see for the "Compiled Successfully" and then test https://platformweb/cas/logout again to see if it is working
* If my container had already been started (or if I still see that error after it has "Compiled Successfully") I restart Platformweb by making sure I'm in the Platform directory and running `docker-compose down; docker-compose up -d` (or `devrs` if you have your alias commands set up)
* Then I open the logs with logs the command `docker-compose logs -f` (or `devl` if you set up your alias commands) and check to see for the "Compiled Successfully" 
* After platformweb compiles successfully, I make sure I am in the nginx-dev directory and restart that as well by running `docker-compose down; docker-compose up -d` (or `devrs` if you have your alias commands set up)
* Then test https://platformweb/cas/logout again to see if it is working

