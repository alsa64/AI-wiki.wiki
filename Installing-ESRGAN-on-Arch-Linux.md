For this you will need to have `yay` and `base-devel` installed. If you don't have it, there are a lot of tutorials out there. If people ask, I may just add the 3 commands you need to enter to install it.
You also need Arch Linux or another Linux Distribution that is based on it.

1. We will install the requirements:

    * If you have and use a NVIDIA GPU:

    ```bash
    yay -S cuda cudnn python-pytorch-cuda python-torchvision opencv
    ```

    * If you don't have a NVIDIA GPU:

    ```bash
    yay -S python-pytorch python-torchvision opencv
    ```

2. Now we clone ESRGAN (old architecture)
    Go into the folder where you want to put ESRGAN in.
    ```bash
    git clone https://github.com/xinntao/ESRGAN/tree/aceb85730832001ec1fa3a77bd6856b75e1d0e87
    ```

3. That was it, have fun using ESRGAN.