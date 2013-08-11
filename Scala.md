```sh
brew install scala
brew install sbt
brew install play
```

Configure `SBT_OPTS` in `~/.sbtconfig`:

```sh
SBT_OPTS="-XX:+CMSClassUnloadingEnabled -XX:MaxPermSize=256M"
```