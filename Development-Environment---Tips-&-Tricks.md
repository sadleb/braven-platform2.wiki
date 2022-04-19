TODO: add to this page

# Sign out of Platform

If you're getting permission denied errors on platform.braven.org or platformweb, try hitting the force-logout URL and logging in again. On platformweb, that's `https://platformweb/cas/logout`.

# Managing test users
See [Test & Demo Accounts](https://github.com/bebraven/platform/wiki/Test-&-Demo-Accounts)

# Seeing if Heroku Connect is working
Open the rails console and make sure `HerokuConnect::Contact.first` returns something. For more troubleshooting hints see [Heroku Connect Troubleshooting](https://github.com/bebraven/platform/wiki/Salesforce#troubleshooting)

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

