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

![image](https://github.com/user-attachments/assets/2e6048f4-57b4-41a4-a334-fbd91a1e3427)

Download specific tkinter files by adding this line under `dependencies` in your .yaml file:

```yaml
- conda-forge::tk=*=xft_*
```

The solution is found in this [thread](https://github.com/ContinuumIO/anaconda-issues/issues/6833#issuecomment-1805812007)

