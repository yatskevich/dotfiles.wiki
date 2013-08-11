# Basic installation
```sh
brew install scala
brew install sbt
brew install play
```

Configure `SBT_OPTS` in `~/.sbtconfig`:

```sh
SBT_OPTS="-XX:+CMSClassUnloadingEnabled -XX:MaxPermSize=256M"
```

# SBT Plugins

* https://github.com/mpeltonen/sbt-idea
```sh
mkdir ~/.sbt/plugins
echo 'addSbtPlugin("com.github.mpeltonen" % "sbt-idea" % "1.5.1")' > ~/.sbt/plugins/build.sbt
```