A "feature flag" is a tool that allows developers to easily toggle between two options in the code. Feature flags have two primary uses: 

1. Merge in a large new module piece-by-piece. By putting this new code behind a feature flag, we can ensure it doesn't actually run until the entire feature is ready to launch. This allows us to work in smaller, easier-to-digest PR's.
2. We can quickly and easily toggle between proven old code and new-but-risky code. Should the code blow up the system, we can toggle back to the old functionality with a very quick fix; much easier and faster than rolling back code and redeploying.

This page will explain how to write code using feature flags, and how to turn these flags on/off in the Braven environment.

### Code
```
require 'feature_flag'

def illuminate_room
  # ...other code...

  if FeatureFlag.new.enabled?('FLAG_ELECTRIC_LIGHTBULB')
    flip_light_switch()
  else
    light_candle()
  end

  # ...other code...
end
```

Use a feature flag to route the code through one of two different paths. If the flag is ON, we do the new functionality. If the flag is OFF, we stick with the old functionality.

### FeatureFlag helper
The FeatureFlag class abstracts the logic to check whether a flag is enabled. For now, the appropriate syntax is `FeatureFlag.new.enabled?('FLAG_FUNCTIONALITY_NAME')`, though the goal is simplify that syntax.

### Turning flags on/off
In production, we will set the feature flags using Heroku config variables. These can be found and edited on the ["Settings"](https://dashboard.heroku.com/apps/braven-platform-highlander/settings) tab of the Heroku Dashboard. (As of Dec 15, 2022) I'm not sure if everyone will have "edit" permissions; if you don't have them, ask a senior developer to add the flag for you.

Create a new "config var" and name it `FLAG_[FUNCTIONALITY_NAME]` and set it to `0`. Ideally, name the flag after the "new" functionality. You will then be able to access that flag as a field in ENV. When you are developing in your local environment, simply add the flag to your `.env` file and restart your Docker container.

If the codebase cannot find that flag, it will return false; which is why it is a good idea to arrange the code so that `true` runs the new functionality.

To turn the flag ON, simply change the value from `0` to `100`. If you want to split the flow of users, use a number 0-100 for what percentage  should pass through the new functionality.

### After Stability
Once the new feature is rolled out and has been proven to be reliable, write a new PR to remove the flag-wrapping and the old code. (See below.) Once that code has been deployed to production, you can safely delete the flag from Heroku config and your local environment. [(Example PR)](https://github.com/bebraven/platform/pull/1279)

```
def illuminate_room
  # ...other code...

  flip_light_switch()

  # ...other code...
end
```

Congratulations! You just merged in a big chunk of scary code without blowing up Braven! (Or at least not too badly.)