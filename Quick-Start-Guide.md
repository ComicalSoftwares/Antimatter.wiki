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
4. Inside that terminal, install the required dependencies by running the following command: `pip install pyinstaller customtkinter pyflakes pillow tkterminal CTkMenuBar pypresence pyperclip toml`. There might be missing dependencies so make sure to try and lauch "main.py" to make sure you have everything.

5. Then run this command: `pyinstaller --noconfirm --onefile --windowed --name "Antimatter" --icon 'AppIcon.png' --add-data 'colorschemes:colorschemes' --add-data 'copy:.'  --add-data 'paste:.'  --add-data 'term:.'  --add-data 'code:.'  --add-data 'cut:.'  --add-data 'issues:.'  --add-data 'redo:.' --hidden-import="PIL._tkinter_finder" 'main.py'`._(This step is Optional)_

6. If you you want to have Antimatter as a clickable icon inside your applications menu, make a new script inside `~/.local/share/applications/` and name it `antimatter.desktop`. Then paste the following: _(This step is Optional)_
```desktop
[Desktop Entry]
Type=Application
Name=Antimatter
Exec=/home/rocky/.Antimatter/Application/Antimatter
Icon=/home/rocky/.Antimatter/Application/AppIcon.png
Terminal=false
StartupWMClass=Comical
Category=Development;IDE
```

### For Microsoft Windows
On this Operating System, an installer can be downloaded and executed from the releases page.
No complex installation steps are needed to be followed, Nice!

If you still need to know how to do it then:
1. Head over to the [releases](https://github.com/ComicalSoftwares/Antimatter/releases) page.
2. Find and open the latest release available.
3. Scroll down to the download section and click on `installer.exe` or something similar to it.
4. Wait for the download to finish, then open the downloaded file.
5. A pop-up will show up asking for your permission to run the application with administrator privileges.
6. Follow the on-screen instructions and wait for the installation to finish. It shouldn't be too hard.

## Antimatter's features
Now that we're done installing the software, it is time to actually learn how does it work. From what you can see, we have a few buttons on the main screen. Definitely not something intimidating for a developer, you have your code editor, a sidebar for common actions, and a top bar for less-common but useful functions organized in groups to keep the interface clean.

<img alt="Main" src="https://github.com/user-attachments/assets/809f3030-0daa-44c1-ace8-5dddbe035a0d" />
<img alt="extra" src="https://github.com/user-attachments/assets/6d909214-08b4-4f90-8031-3c44b54816f3" />

1. Code Editor
2. Side bar
3. Top bar
4. Terminal
5. Terminal window
6. Issues window

### Side bar
<img alt="side" src="https://github.com/user-attachments/assets/6771fc3d-7d54-4572-8c66-bddb62b92939" />


On the side bar, we have 7 buttons.
1. **Undo**.
2. **Redo**.
3. **Copy**.
4. **Paste**.
5. **Cut**.
6. **Toggle terminal view**: Shows the terminal. After clicking on it, you will notice the icon changes as well as the code editor disappearing. Clicking on the new icon restores the code editor and removes the terminal from the main view. 
7. Show **issues** detected inside the current file.
>[!NOTE]
>Note that the terminal cannot execute interactive CLI apps, which means that after running a command you won't be able to give any new input until the command fully finished executing. This is due to the limitations of the tkterminal library.

### Top bar
On the top bar, we have 3 buttons, if you click one of them, a group of buttons will appear in a spare menu.
1. File
* **New file**: Discards all unsaved changes and creates a brand new, unnamed file.
* **Open file**: Discards all unsaved changes and opens an existing file on the system.
* **Save**: Saves the current file.
* **Save As**: Saves the current file with a brand new name.
2. Task
* **Run**: Toggles terminal view and executes a python file for debugging purposes.
* **Run without debugger**: Only used for GUI applications. It will execute a python file but won't show a debugger. Useful to see the app run from a user-perspective.
* **Build project**: Asks you to open a build template to start compiling your project in the background. [See how to make a build template](#Building-my-project)
* **Open a new terminal window**: Opens the Antimatter tkterminal inside a brand new window.
3. Tools
* **Open Documentation**: Will redirect you to this Wiki :D
* **Configure Project**: Creates and activates a .venv environment
* **Update Antimatter**: Only checks for updates, the update must still be done manually... the old school way.
* **Reconnect to discord**: Refreshes the Discord rich presence connection.

## Getting into the workflow
After learning what each feature of Antimatter does, it is time to get you into the workflow. Let's make a simple "Hello World" script to apply our knowledge.

### Create a file
To get started into Python development. We obviously need to create a file so we can work on.

You can skip this step and start typing right away, or if you're a psychopath.. then go to `File > New file`

### Start scripting
Lets make something simple. I've made 2 starter templates, they're both simple and easy to understand. One says "Hello World" inside the terminal, the other one says it inside a Tkinter window.

Type manually or paste one of them:
```python
print("Hello World")
```
```python
# Let's import Tkinter
import tkinter as tk

# Let's configure the main window
root = tk.Tk()
root.title("Hello world template in Tkinter")

# Let's make the label that will contain our "Hello World" text
hi = tk.Label(root, text="Hello World")
hi.pack()

# This mainloop ensures the window doesn't disappear the second we launch it
root.mainloop()
```

After that, save your file by going to `File > Save As` and giving it a name.

### Test the script
Now its time to test our script !

Go to `Task > Run` or just press `Ctrl + F5` on your keyboard and Ta-Da ! We successfully made a Python script inside of Antimatter for the 1st time. Huge achievement isn't it ?

## Keyboard Shortcuts YOU NEED TO KNOW
Did I mention `Ctrl + F5` earlier ? Well, time to teach you some life saving keyboard shortcuts you need to know. This will save you a lot of time _(And apparently, this makes you among professional programmers.. Shhhhh no one needs to hear that.)_

* New File:`Ctrl + N`
* Save File:`Ctrl + S`
* Save File As:`Ctrl + Shift + S `
* Run:`F5`
* Compile:`Ctrl + F5`
* Open File:`Ctrl + O`

## Building my project
I mentioned earlier that Antimatter can build your projects for you. All you need to do is to create a build template, which saves you time from manually typing the command inside your terminal.

### Creating a build template
1. Create a text file
2. Write inside that text file your pyinstaller command (or whatever compiler your use)
3. Save it and you're done. Next time you want to build, press `Ctrl + F5` and select your build template.

Looks like a joke, but its incredibly useful.