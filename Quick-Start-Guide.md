# Getting Started
Welcome to **Antimatter**, the lightweight and blazing fast IDE made for python development. You are here reading this likely because:
- You are tired of bloated alternatives such as PyCharm & VS Code that eat a lot of resources for absolutely no reason.
- You want to try a new way for typing python scripts.
- You want to be unique.

Well, turns out you don't need to be a genius to understand how it works. I've taken the time to make Antimatter as user-friendly as possible, as well as documenting every single function and explaining their jobs.

> [!WARNING]
> Since the software is still in its early Alpha stage, it is better to use it for non-important projects as the IDE can be sometimes unstable or have bugs we didn't notice. Expect a slight learning curve for streamlined workflow.

## Installation
To get started, you need to install Antimatter. This changes radically depending on your operating system (Windows, Linux).

### For Linux
On Linux, you can build the software from source. This can take a bit of time, but we're working on making an installer to do it for you in order to save you time, it is expected to see the installer being bundled with the next versions of Antimatter soon (Maybe with version 1.3 Alpha or later). A Flatpak version of the application will also come soon, but we need to make sure Antimatter isn't too buggy before submitting the build to Flathub.

Anyways, here are the steps you need to take in order to install Antimatter on your Linux distribution:

#### Building from source:
1. Install **Git** or **Download the source code** from Github:
    - To install Git, run the following command:
      - For **redhat-based** distros (like Fedora): `sudo dnf install git`
      - For **Ubuntu-based** distros (Like Linux Mint or Zorin): `sudo apt install git`
    - To download the source code from Github, go to the main page of the repository, then click "Code" and select "Download Zip".
2. After installing Git, clone the repository using the following command: `git clone https://github.com/ComicalSoftwares/Antimatter.git`
    > If you downloaded the source code manually from Github, simply unzip the .zip file you got.
3. Once you got the files, move them wherever you want or keep them where they are. It doesn't matter just open the source code's folder and open a new terminal inside that directory.
4. Inside that terminal, install the required dependencies by running the following command: `pip install pyinstaller customtkinter pyflakes pillow tkterminal CTkMenuBar pypresence`

**The following steps are completely optional !**

5. Then run this command: `pyinstaller --noconfirm --onefile --windowed --name "Antimatter" --icon '/path/to/AppIcon.png' --add-data '/path/to/colorschemes:colorschemes' --hidden-import="PIL._tkinter_finder" '/path/to/main.py'`. Replace `/path/to/` with the actual path to "AppIcon.png", the "colorschemes" folder and to "main.py".

6. If you you want to have Antimatter as a clickable icon inside your applications menu, make a new script inside `~/.local/share/applications/` and name it `antimatter.desktop`. Then paste the following:
```