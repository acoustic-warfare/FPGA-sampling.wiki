There were various problems to setting up the computers to build the project and use Vivado. This is a list of some of the important and hard to find fixes that were made. 
# Install zsh and acctivator
## zsh
``` Shell
sudo apt install zsh
cat /etc/shells
echo $SHELL
command -v zsh
command -v zsh | sudo tee -a /etc/shells
sudo chsh -s $(which zsh) $USER
```

## curl, git, more
``` Shell
sudo apt install curl wget git
sudo apt install htop
```

## ohmyzsh
``` Shell
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
git clone https://github.com/zsh-users/zsh-autosuggestions.git $ZSH_CUSTOM/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git $ZSH_CUSTOM/plugins/zsh-syntax-highlighting
```

## Powerline fonts
``` Shell
sudo apt install fonts-powerline
```

## aactivator
``` Shell
install .deb file from github releases
sudo apt install /home/ivar/Downloads/aactivator_2.0.0_all.deb
sudo apt install pip
sudo apt install mlocate
sudo apt autoremove
pip install --upgrade virtualenv
Go to the project directory and run the last command:
virtualenv -p python3 venv
```

## RTL tools
``` Shell
sudo apt install verilog
sudo apt install gtkwave
sudo apt install libcanberra-gtk-module libcanberra-gtk3-module
```

# Configure zsh and aactivator
to be able to run .activate.sh automatically and make configure zsh with some nice features copy the following to .zshrc
## New version

``` Shell
# Add .local/bin to path (python exec gets stored here)
export PATH=/home/$USER/.local/bin:$PATH

# Add GHDL to path
export PATH=/usr/local/bin:$PATH

# Set umaks to don't allow other user to write to your files
umask 022

# OH-MY-ZSH settings
export ZSH="/home/$USER/.oh-my-zsh"
ZSH_THEME="agnoster"
HIST_STAMPS="yyyy-mm-dd"
HYPHEN_INSENSITIVE="true"
plugins=(git pip zsh-autosuggestions zsh-syntax-highlighting)
source $ZSH/oh-my-zsh.sh

# Activator
eval "$(aactivator init)"

# Terminal Start picture, just for fun
python3 -c '
from random import randint
from os import get_terminal_size

stripe_piece = "█"
size = 1

# Set colors
rnd0 = randint(0, 255)
rnd1 = randint(0, 255)
color0 = lambda n: f"\033[38;5;{n}m"
color1 = lambda n: f"\033[38;5;{n}m"
stripe0 = [(color0(rnd0 + n % 256)) for n in range(get_terminal_size().columns // size)]
stripe1 = [(color1(rnd1 + n % 256)) for n in range(get_terminal_size().columns // size)]

# Print it
for s in stripe0:
    print(s + stripe_piece * size, end="")

print("\033[0m")  # Reset color at the end

text_to_center = "\033[1m Ivar_i_skolan \033[0m"
terminal_width = get_terminal_size().columns
padding = (terminal_width - len(text_to_center)) // 2
centered_text = " " * padding + text_to_center
print(centered_text)

for s in stripe1:
    print(s + stripe_piece * size, end="")

print("\033[0m")  # Reset color at the end
'

### ARCHIVE EXTRACTION
# usage: ex <file>
ex ()
{
  if [ -f "$1" ] ; then
    case $1 in
      *.tar.bz2)   tar xjf $1   ;;
      *.tar.gz)    tar xzf $1   ;;
      *.bz2)       bunzip2 $1   ;;
      *.rar)       unrar x $1   ;;
      *.gz)        gunzip $1    ;;
      *.tar)       tar xf $1    ;;
      *.tbz2)      tar xjf $1   ;;
      *.tgz)       tar xzf $1   ;;
      *.zip)       unzip $1     ;;
      *.Z)         uncompress $1;;
      *.7z)        7z x $1      ;;
      *.deb)       ar x $1      ;;
      *.tar.xz)    tar xf $1    ;;
      *.tar.zst)   unzstd $1    ;;
      *)           echo "'$1' cannot be extracted via ex()" ;;
    esac
  else
    echo "'$1' is not a valid file"
  fi
}
```

## Old version
``` Shell
# Add .local/bin to path (python exec gets stored here)
export PATH=/home/$USER/.local/bin:$PATH

# Add GHDL to path
export PATH=/opt/ghdl/bin:$PATH

# Set umaks to don't allow other user to write to your files
umask 022

# OH-MY-ZSH settings
export ZSH="/home/$USER/.oh-my-zsh"
ZSH_THEME="agnoster"
HIST_STAMPS="yyyy-mm-dd"
HYPHEN_INSENSITIVE="true"
plugins=(git pip)
source $ZSH/oh-my-zsh.sh

# Activator
eval "$(aactivator init)"

# Terminal Start picture, just for fun
python3 -c '
from random import randint
from os import get_terminal_size

she = """
  ██  ██   
██████████ 
  ██  ██   
██████████ 
  ██  ██   

""".splitlines()

bang = """
██  
██  
██  

██  
""".splitlines()
# Figure size
size = len(she[1]) + len(bang[1])

# Set colors
rnd = randint(0, 255)
color = lambda n: f"\033[38;5;{n}m"
shebangs = [(color(rnd + n % 256), color(rnd + n*n-(n+2) % 256)) for n in range(get_terminal_size().columns // size)]

# Print it
for s, b in zip(she, bang): 
  print(*("".join([n,s,m,b]) for n, m in shebangs), sep="")
print("\033[0m")
'

### ARCHIVE EXTRACTION
# usage: ex <file>
ex ()
{
  if [ -f "$1" ] ; then
    case $1 in
      *.tar.bz2)   tar xjf $1   ;;
      *.tar.gz)    tar xzf $1   ;;
      *.bz2)       bunzip2 $1   ;;
      *.rar)       unrar x $1   ;;
      *.gz)        gunzip $1    ;;
      *.tar)       tar xf $1    ;;
      *.tbz2)      tar xjf $1   ;;
      *.tgz)       tar xzf $1   ;;
      *.zip)       unzip $1     ;;
      *.Z)         uncompress $1;;
      *.7z)        7z x $1      ;;
      *.deb)       ar x $1      ;;
      *.tar.xz)    tar xf $1    ;;
      *.tar.zst)   unzstd $1    ;;
      *)           echo "'$1' cannot be extracted via ex()" ;;
    esac
  else
    echo "'$1' is not a valid file"
  fi
}
```

Download aactivator from github.
When entering the project folder it might say cowardly refucing when trying to run the .activate.sh the run this command:
``` shell 
chmod -R og-w $HOME
```


# Some commands to help with python and venv
``` shell 
sudo apt install wget build-essential libncursesw5-dev libssl-dev \
libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev

sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt install python3.11

sudo apt install python3.11-venv

python3 -m venv venv 

sudo apt install pipx
pipx ensurepath
```

To install with pip in venv example: 
``` shell 
./venv/bin/pip install numpy
```
# Vivado install tips
If Vivado downlad gets stuck on device list use the following commands:
``` shell 
apt update
sudo apt upgrade
sudo apt install libncurses5
sudo apt install libtinfo5
sudo apt install libncurses5-dev libncursesw5-dev
sudo apt install ncurses-compat-libs
sudo apt install libfuse2
```
    
Remember to install board-files to vivado this can be found in the [user manual](https://github.com/acoustic-warfare/FPGA-sampling/wiki/User-Manual)
Some folders might need chmod 777 for all of this to work. 

Remember to also install cable-drives this too can be found in the [user manual](https://github.com/acoustic-warfare/FPGA-sampling/wiki/User-Manual)


# GHDL
This seems to work
Downlad GHDL 2.0.0 zip
``` shell 
mkdir ghdl-objs
cd ghdl-objs
./configure --prefix=/usr/local
/home/USER_NAME/Downloads/ghdl-2.0.0/configure --disable-werro
sudo chmod 777 -R /usr/local/include/ghdl    
make (in the folder ghdl-objs)
make install 
``` 

# VUnit
Try removing venv and reinstall it whit GHDL.
Download VUnit from source:
``` shell 
git clone --recurse-submodules https://github.com/VUnit/vunit.git
python setup.py install (in the correct folder)
```

You can also try adding the following lines to run.py:
``` python
import sys
sys.path.append("/home/toad/vunit/")
```

# GTKwave
In setting.jason for user add:
``` JSON
 "terminal.integrated.env.linux": {
        "GTK_PATH": ""
   }
```
or write in terminal: unset GTK_PATH

If it says something like this:
Gtk-Message: 09:00:11.008: Failed to load module gail 
Gtk-Message: 09:00:11.008: Failed to load module atk-bridge

``` shell 
sudo apt purge libatk-adaptor
sudo reboot

unset GTK_MODULES
GTK_MODULES= gtkwave
```


