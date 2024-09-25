1. Application startup failed

```
Failed to bind properties under 'application' to com.github.schaka.janitorr.config.ApplicationProperties:

    Reason: java.lang.NullPointerException: Parameter specified as non-null is null: method com.github.schaka.janitorr.config.ApplicationProperties.<init>, parameter mediaDeletion

Action:

Update your application's configuration
```

This usually means you haven't mapped your `application.yml` into the container correctly. Refer to the readme.
Janitorr cannot find a missing property. The reason it's missing is because you were meant to load it in from the config file.