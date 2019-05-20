- [Deorder's scripts](https://github.com/deorder/ctp-texture-upscaler)
    - [Deorder's scripts](https://github.com/deorder/ctp-texture-upscaler) scripts make using ESRGAN a lot more convenient. 
    - They require bash. To use Bash on windows, you can use [git bash](https://git-scm.com/downloads), [msys2](https://www.msys2.org/) or [Cygwin](https://cygwin.com/).
    - **Don’t** use [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux) (Windows Subsystem for Linux) if you run ESRGAN on a **NVIDIA** GPU since WSL **doesn’t support GPU acceleration**, which makes it unable to run ESRGAN in CUDA mode.

- [Honh's crop-upscale-merge](https://github.com/ptrsuder/crop-upscale-merge)
    - like less powerful version of Deorder's scripts, but it has a GUI and is nice and easy to use. 
    - Since it uses .NET it requires Windows. 
    - This one might be especially useful for beginners on windows who run into VRAM limitations.
    - [PrincessPotato / Kartoffel made a Guide for it that includes installation instructions for ESRGAN](https://www.youtube.com/watch?v=fWQGRN5CiA0)

- Linux: 
    - There are a lot of different Linux Distributions, you can choose any of them, if you decide to go that route:
        - **I recommend [Arch Linux](https://www.archlinux.org/)** unlike most other Distributions it allows you to completely customize your installation, but requires a lot of time and patience, there is a nice written guide on it's wiki. The main advantage beside the possible customization is that arch has no *version* it is a rolling release, which means as soon as there is an update you will get it, that includes the Linux kernel and drivers, so you might have a better time on arch based distributions than on others.
        - If you don't have time or patience to install it the hard way, [Antergos](https://antergos.com/) or [Manjaro](https://manjaro.org/) are also a good options that are based on arch.
        - Finally, while I don’t like it, many people use [Ubuntu](https://www.ubuntu.com/), many tools where made on that distribution, mainly because so many people use it, but despite that you might have a harder time there, especially with installing the NVIDIA driver and CUDA.