# ESRGAN on Windows

This tutorial will help you to install ESRGAN on Windows, by showing you step by step with images how to do it.

No knowledge of Python or coding is necessary to follow this guide. 

If you have any problems during or after the installation feel free to ask any questions on our [Discord server](https://discord.gg/SxvYsgE) and we will try to help you out. 

Our goal is to open up A.I. upscaling to everyone not just to those who can pay lots of money or are good at coding.

Before you start make sure that your **driver is up-to-date** if you have an **Nvidia GPU** to make sure it supports the newest cuda version. If you want to be on the save site, use the [cuda driver](https://developer.nvidia.com/cuda-downloads).

## Installing ESRGAN

1. Get the latest 64-bit Python 3 stable release here: [Python Download](https://www.python.org/downloads/windows/)
![1-python-link](https://github.com/alsa64/AI-wiki/raw/master/res/1-python-link.jpg)
2. Run the installer and make sure that `Add Python 3.*x* to Path` and `Install launcher for all users (recommended)` is selected, then click on Customize installation.
![1-python-link](https://github.com/alsa64/AI-wiki/raw/master/res/2-installer-1.jpg)
3. Make sure that every Option is selected and click on next.
![1-python-link](https://github.com/alsa64/AI-wiki/raw/master/res/3-installer-2.jpg)
4. Mirror my selections and click on install (Make sure that the install location contains no spaces).
![1-python-link](https://github.com/alsa64/AI-wiki/raw/master/res/4-installer-3.jpg)
5. You have now successfully installed Python3. Click on Close now.
6. Press <Windows/Super key> + R. Enter `cmd` and click on `OK`
![6-run](https://github.com/alsa64/AI-wiki/raw/master/res/6-run.jpg)
7. We will now install Pytorch:
    1. If you have a Nvidia graphic card enter the following command in the cmd:
    ```bash
    pip install https://download.pytorch.org/whl/cu100/torch-1.0.1-cp37-cp37m-win_amd64.whl
    ```
    ![cmd-NV](https://github.com/alsa64/AI-wiki/raw/master/res/7-Nvidia.jpg)
    2. If you have an AMD / Intel graphic card enter the following command in the cmd:
    ```bash
    pip install https://download.pytorch.org/whl/cpu/torch-1.0.1-cp37-cp37m-win_amd64.whl
    ```
    ![cmd-CPU](https://github.com/alsa64/AI-wiki/raw/master/res/7-CPU.jpg)
    3. If the command won't work for you, please report it and get a new one in the meantime here [Pytorch Website](https://pytorch.org/get-started/locally/). Select Stable, Windows, Pip, your Python version and your cuda version (should be the newest) or None for AMD / Intel users.
8. Press Enter.
9. Now we install the other requirements for running and training ESRGAN and SFTGAN. Enter:
```bash
pip install numpy opencv-python torchvision
```
![cmd-CPU](https://github.com/alsa64/AI-wiki/raw/master/res/8-pip.jpg)

10. Choose a folder where you want to install ESRGAN. Because of the maximum path length limitation in windows, I recommend something as short as possible like: `C:\ctp\esrgan\`
    1. Create a folder called `ctp` (That will come in handy if you want to install Deorders scripts later)
    2. In the `ctp` folder create a folder called `esrgan`
    3. Open the `esrgan` folder.
11. Now it is time to download ESRGAN:
    1. Go to [the ESRGAN GitHub Repo](https://github.com/xinntao/ESRGAN)
    2. Click on `Clone or Download`
    3. Click on `Download ZIP`
![cmd-CPU](https://github.com/alsa64/AI-wiki/raw/master/res/10-github.jpg)
12. Extract the contents of the folder into your `C:\ctp\esrgan` folder you created in step 10. It should already be open and look like this:
![cmd-CPU](https://github.com/alsa64/AI-wiki/raw/master/res/11-explorer.jpg)
13. Now it is time to download and install the default ESRGAN models:
    1. Go to the [ESRGAN Pretrained Models Google Drive](https://drive.google.com/drive/folders/17VYV_SoZZesU6mbxz2dMAIccSSlqLecY)
    2. Download both files.
    3. Put the two `.pth` files that you have just downloaded into your `models` folder in your `esrgan` folder 
        1. For example in: 
        ```
        C:\ctp\esrgan\models\
        ```
14. If you have a Nvidia Graphic Card, then you have successfully installed ESRGAN, congratulations!
15. But If you have an AMD / Intel Graphic Card then open `test.py` in your ESRGAN folder with a text editor.
    
    1. Change:

    ```python
    device = torch.device('cuda') # if you want to run on CPU, change 'cuda' -> cpu
    ```
    into
    ```python
    device = torch.device('cpu') # if you want to run on CPU, change 'cuda' -> cpu
    ```



## Using ESRGAN to upscale images
Now that you have installed ESRGAN you can upscale images:
1. Put the pictures/textures you want to upscale into the LR\ folder.
2. Shift right click in your esrgan\ folder and select “Open PowerShell window here” 
For some users it might say Command Line instead if that is the case for you open it and procced
3. Enter: 
```bash
python test.py models/<theModelYouWantToUse>.pth
```
4. Don't enter `<theModelYouWantToUse>.pth` Instead replace that with the name of a model of course.
As an example, for the default model it would be: “python test.py models/RRDB_ESRGAN_x4.pth”
5. The results will be in the results\ folder (For example: C:\ctp\esrgan\results)

## Tips when using ESRGAN

1. When upscaling **compressed textures** use a 1x decompression model for the format first and or downscale them first by at least 50% with `nearest neighbor` or `box` filtering first, before upscaling them in ESRGAN.
2. ESRGAN runs **much** faster on Nvidia GPUs, you can compile pytorch youself for AMD GPUs but at the moment that is quite difficult to do.
3. **Consider Linux** to get a small but noticable speed boost, almost all A.I. tools on GitHub were made with Linux in mind. The speed boost is especially noticable when training or when using Deorder's scripts.
4. If you **run out of VRAM**, use **Deorder’s scripts**, which will split the texture in smaller parts first.
5. If you have textures in subfolders, use Deorder’s scripts, they fully support subfolders.
6. If your textures contain an Alpha channel (transparency), use Deorder’s scripts, split and recombine the color and alpha channels.
7. Try out different Models. On our GitHub you will find a lot of different Models, that we trained our self.
8. If you are still not happy with the results despite having tried out different models, consider training your own and sharing it with us later.

## Useful Links
- [Deorder's scripts](https://github.com/deorder/ctp-texture-upscaler)
    - [Deorder's scripts](https://github.com/deorder/ctp-texture-upscaler) scripts make using ESRGAN a lot more convenient. 
    - They require bash. To use Bash on windows, you can use [git bash](https://git-scm.com/downloads), [msys2](https://www.msys2.org/) or [Cygwin](https://cygwin.com/).
    - **Don’t** use [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) (Windows Subsystem for Linux) if you run ESRGAN on a **Nvidia** GPU since WSL **doesn’t support GPU acceleration**, which makes it unable to run ESRGAN in cuda mode.

- Linux: 
    - There are a lot of different Linux Distributions, you can choose any of them, if you decide to go that route:
        - **I recommend [Arch Linux](https://www.archlinux.org/)** unlike most other Distributions it allows you to completely customize your installation, but requires a lot of time and patience, there is a nice written guide on it's wiki. The main advantage beside the possible customization is that arch has no *version* it is a rolling release, which means as soon as there is an update you will get it, that includes the linux kernel and drivers, so you might have a better time on arch based distros than on others.
        - If you don't have time or patience to install it the hard way, [Antergos](https://antergos.com/) or [Manjaro](https://manjaro.org/) are also a good options that are based on arch.
        - Finally, while I don’t like it, many people use [Ubuntu](https://www.ubuntu.com/), many tools where made on that distribution, mainly because so many people use it, but despite that you might have a harder time there, especially with installing the Nvidia driver and cuda.
