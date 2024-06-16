# Problems faced along the way
## Could not build wheels for PyGOObject
```bash
sudo apt install libgirepository1.0-dev
```
## If PyAudio doesn't work for your Linux installation
```bash
sudo apt-get install python3.11-dev
sudo apt install portaudio19-dev
python3 -m  pip install PyAudio
```

## GUI not rendering
This is an issue with customtkinter and conda's libraries for the rendering. The problem looks like this:

Download specific tkinter files by adding this line under `dependencies` in your .yaml file:

```yaml
- conda-forge::tk=*=xft_*
```

The solution is found in this [thread](https://github.com/ContinuumIO/anaconda-issues/issues/6833#issuecomment-1805812007)

