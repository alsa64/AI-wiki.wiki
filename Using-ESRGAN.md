## Using ESRGAN to upscale images
Now that you have installed ESRGAN you can upscale images:
1. Put the pictures or textures you want to upscale into the `LR` folder.
2. Open a terminal window and navigate to the `esrgan` folder. 
    - For Windows Shift right click in your `esrgan` folder and select `Open PowerShell window here`. For some users it might say `Command Line` instead, if that is the case for you click on that and procced.
    - For Linux / MacOS users the process is similar. File managers like Nautilus for example allow you to open a terminal in a folder. If that isn't an option for you can can also navigate using commands. `cd` allows you to navigate and `pwd` shows you the current folder. `cd ..` goes one directory down (for example from `/home/combi/code/git/ctp` to `/home/combi/code/git`). Use `cd /path/to/whatever` to navigate to absolute (full) paths or `cd some-foder-in-the-current-folder` to navigate to a folder in the current open folder. (`pwd` = print working directory; cd = change directory) If you want to find out more about a command you can just type `man the command-you-want-to-know-about` or use the internet.
3. Enter:
    1. On Windows:
    ```bash
    python test.py models/<theModelYouWantToUse>.pth
    ```
    2. On Linux:
    ```bash
    python test.py models/<theModelYouWantToUse>.pth
    ```

4. Don't enter `<theModelYouWantToUse>.pth` Instead replace that with the name of a model of course.
As an example, for the default model it would be: `python test.py models/RRDB_ESRGAN_x4.pth`
5. The results will be in the `results` folder.

## Tips when using ESRGAN

1. When upscaling **compressed textures** use a 1x decompression model for the format first and or downscale them first by at least 50% with `nearest neighbor` or `box` filtering first, before upscaling them in ESRGAN.
2. ESRGAN runs **much** faster on Nvidia GPUs, you can compile pytorch youself for AMD GPUs but at the moment that is quite difficult to do.
3. If you are on Windows then **Consider Linux** to get a small but noticable speed boost, almost all A.I. tools on GitHub were made with Linux in mind. The speed boost is especially noticable when training or when using Deorder's scripts.
4. If you **run out of VRAM**, use **Deorder’s scripts**, which will split the texture in smaller parts first.
5. If you have textures in subfolders, use Deorder’s scripts, they fully support subfolders.
6. If your textures contain an alpha channel (transparency), use Deorder’s scripts, split and recombine the color and alpha channels.
7. Try out different models. On our GitHub you will find a lot of different Models, that we trained our self.
8. If you are still not happy with the results despite having tried out different models, consider training your own and sharing it with us later.
