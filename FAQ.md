**Q: Why are additional libraries being created? There are constant writes to my drives and it doesn't work that well.**

A: You can turn this feature off entirely. Jellyfin doesn't offer collections that are just a list of existing media similar to Plex. This was my "clever" workaround and it does the trick for some people - less so for others.

**Q: Can we have media deletion after it was watched?**

A: No. This goes against what Janitorr intends to do. Jellyfin Media Cleaner plugin exists for cases like that. I also want to make sure Janitorr keeps your media for as long as possible (until your drives are full) and only deletes when absolutely necessary. It makes no sense to delete media that is still in use or was popular enough at one point, that the next user you set up may want to watch it too.

**Q: How is movie/tv show age determined? Why are some movies deleted and others are not?**

A: Age, by default, is determined by when something was grabbed most recently by the arrs. Manual imports into the arrs do not count and there is currently no easy way to add this. Additionally, if you set up Jellystat and watch a movie or an episode of a TV show for at least 60 seconds, the 'grab date' gets overwritten with the latest watch date for either that movie or that entire season.

**Q: How does Leaving Soon work?**

A: Leaving Soon works as an offset to deletion times. It determines the time window in which media will appear in the collection before it gets deleted. Therefore, if your expiration time for media is set to 90 days and `leaving-soon` is set to 14 days, your collection will be made up of media that's 76 to 89 days old and on the 90th day, it will get deleted.


**Q: How is disk space determined for deletion?**

A: Janitorr can check a certain directory for available space. It uses Java's API to do this but the result should be similar to any other tool that uses the underlying Linux filesystem(s). In case your media is split across several drives, Janitorr can be pointed to check a specific path to perform this check.

#### Q: I'm having trouble setting up file logging properly. 
A: If file logging doesn't work as explained in the readme, here are the full properties you may access to configure it. You can change the path yourself.

```
logging:
  file:
    path: "/logs"
    name: "/logs/janitorr.log"
  logback:
    rollingpolicy:
      max-history: 14
      max-file-size: 100MB
      clean-history-on-start: true
  threshold:
    file: TRACE
```


**Q: Can you add notifications?**

A: This is outside the scope of Janitorr. You can set up hooks in the *arrs, since deletion is done via them or Jellyfin, if you enable deletion as well. Additional features in Janitorr make little sense and require extra work without any real benefit.



**Q: Can I mark media to keep from within Jellyfin?**

A: You can enable keeping items favorited in Jellyfin. However, these will have to be matched to your Sonarr and Radarr entries via available meta data. So while this will likely work in 95% of cases, if you want to reliably save media, please use the tags in the *arrs.


**Q: Janitorr claims symlinks are created for Leaving Soon, but I cannot find them.**

A: Have a look [here](https://github.com/Schaka/janitorr/issues/112). There are some users that use an SMB share to access data and did so incorrectly, resulting in that behavior.

**Q: I don't understand `media-server-leaving-soon-dir`, can you explain?**

A: When Janitorr creates this directory, it needs to be told where it finds the folder that it needs to link Radarr/Sonarr media to. However, Jellyfin or Emby may know this directory under a different name (path). E.g. Sonarr and Janitorr may know it as `/media/leaving-soon` but Jellyfin may be set up without Docker and only know it as `/mnt/user/media/leaving-soon`.


**Q: I want to use environment variables for my secrets, like API keys.**

A: Spring-Boot supports this by default. You can use `${ENV_VARIABLE}` inside your `application.yml` file.


**Q: Why is there no GUI? Can you add a frontend?**

A: You couldn't pay me to do frontend development. It would also require moving from a config file to some sort of persistence on disk for all your configs. I don't think that is the way forward.

**Q: Can Janitorr handle multiple instances of Sonarr/Radarr?**

A: Not directly. You need to [run another instance of Janitorr](https://github.com/Schaka/janitorr/discussions/154), but you can reference your Jellyseerr instance to not cause any issues.