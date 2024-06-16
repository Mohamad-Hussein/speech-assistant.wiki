# GUI not rendering
This is an issue with customtkinter and conda's libraries for the rendering. The problem looks like this:


## Solution
Download specific tkinter files by adding this line under `dependencies` in your .yaml file:

```yaml
- conda-forge::tk=*=xft_*
```

The solution is found in this [thread](https://github.com/ContinuumIO/anaconda-issues/issues/6833#issuecomment-1805812007)

