If you wish to install this for a project, then you can use this simple script to download the Engine's source code and clean it up so that you can make easy use of it without having to manually filter out and clean it all up:

```bash
clear
rm -rf TwilightEngineCore/
git clone https://github.com/btabtab/twilight_engine.git
mv twilight_engine/TwilightEngineCore/ .
rm -rf twilight_engine
```

What this does is:
1. Clear the terminal,
2. Cleans up any pre-existing versions of the engine,
3. Downloads the engine from the Github,
4. Moves the Core into it's own folder,
5. Deletes the unused files from the download

## Have Fun!