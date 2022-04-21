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
alias devt='docker-compose exec platformweb bundle exec rspec'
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

# Speeding up your container restart
## Redis taking too long to start
Over time, the size of the Redis volume becomes massive. You can safely blow it away at any time using:
```
docker-compose down
docker volume rm platform_redis-persistent
```
<details>
<summary>If you get: Error response from daemon (click here)</summary>

#### Error message
`Error response from daemon: remove platform_redis-persistent: volume is in use`
#### Solution
Create a `docker-compose-redis.yml` file with the following:
```yaml
version: "3.5"

services:
  platform_redis_persistent:
    image: redis:6.2
    command: redis-server --appendonly yes 
    container_name: redis-persistent
    ports:
      - "6379:6379"
    volumes:
      - redis-persistent:/data

volumes:
  redis-persistent:
```
Then run: `docker-compose -f docker-compose-redis.yml down -v`

Then `rm docker-compose-redis.yml`. Don't ask me why that works.
</details>


TODO: 
General Tips/Tricks
- How to make alias to shorten git commands
- Using grep when looking for specific things in console

TODO: 
Things to try when development environment isn’t working properly:
- Restart container for Platform
- Restart container for nginx
- Check the console for errors
- Make sure ngrok is running

