A "feature flag" is a tool that allows developers to easily toggle between two options in the code. Feature flags have two primary uses: 

1. Merge in a large new module piece-by-piece. By putting this new code behind a feature flag, we can ensure it doesn't actually run until the entire feature is ready to launch. This allows us to work in smaller, easier-to-digest PR's.
2. We can quickly and easily toggle between proven old code and new-but-risky code. Should the code blow up the system, we can toggle back to the old functionality with a very quick fix; much easier and faster than rolling back code and redeploying.

This page will explain how to write code using feature flags, and how to turn these flags on/off in the Braven environment.

### Code
```
def illuminate_room
  # ...other code...

  if ENV['FLAG_ELECTRIC_LIGHTBULB']
    flip_light_switch()
  else
    light_candle()
  end

  # ...other code...
end
```

Use a feature flag to route the code through one of two different paths. If the flag is ON, we do the new functionality. If the flag is OFF, we stick with the old functionality.

### Turning flags on/off
We will set the feature flags using Heroku config variables. These can be found and edited on the ["Settings"](https://dashboard.heroku.com/apps/braven-platform-highlander/settings) tab of the Heroku Dashboard. (As of Dec 15, 2022) I'm not sure if everyone will have "edit" permissions; if you don't have them, ask a senior developer to add the flag for you.

Create a new "config var" and name it `FLAG_[FUNCTIONALITY_NAME]` and set it to `false`. Ideally, name it after the "new" functionality. You will then be able to access that flag as a field in ENV. When you are developing in your local environment, simply add the flag and set it to false. (You will need to restart your Docker container.) 

If you run this code without a flag in the environment file, it _should_ return false; which is why it is a good idea to arrange the code so that `true` runs the new functionality.

To turn the flag ON, simply change the value from `false` to `true`. Should you need to revert, simply change it back to `false`.

### After Stability
Once the new feature is rolled out and has been proven to be reliable, write a new PR to remove the flag-wrapping and the old code. (The end result should look like normal code.) Once that has been merged in, you can safely delete the flag from Heroku config and your local environment.

```
def illuminate_room
  # ...other code...

  flip_light_switch()

  # ...other code...
end
```

Congratulations! You just merged in a big chunk of scary code without blowing up Braven! (Or at least not too badly.)