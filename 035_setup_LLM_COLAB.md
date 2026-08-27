## install and run xterm with following commands:
----------
!pip install colab-xterm 
%load_ext colabxterm 
%xterm

## In the Terminal Run Following Commands:
-------------
apt install screen
apt install zstd


Now 

screen command then 

`screen` 


in mac press 

`Ctrl + A, then Ctrl +D`


`screen -ls` 

There are screens on: 

16644.pts-6.7115e03f6fdb (08/27/2026 01:35:45 PM) (Attached) 

14756.pts-4.7115e03f6fdb (08/27/2026 01:28:28 PM) (Detached) 

13681.pts-0.7115e03f6fdb (08/27/2026 01:24:28 PM) (Detached) 

4098.pts-0.7115e03f6fdb (08/27/2026 12:47:30 PM) (Detached)


If you want to connect to 13681

`screen -r 13681`

If it says it's already attached, use:

`screen -d -r 16644`


## How can know I am in root terminal or screen

echo "STY=$STY"

If you get:

STY=

mean root screen 

echo "STY=$STY"

If you get:

STY=4098.pts-0.7115e03f6fdb

mean screen terminal


## If multiple screen then how can delete 

**Delete a detached screen**

Use:

`screen -S 4098 -X quit`

then 

`screen -ls`






## Inside screen, run following commands:
-------------
curl -fsSL https://ollama.com/install.sh | sh

ollama serve

## Outside screen, on main terminal, run following command:
--------------
ollama pull qwen3.5:9b


ollama run qwen3.5:9b --verbose

----------------------------------------------------------------------------v

## Now expose Ollama to your local Mac

wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb

sudo dpkg -i cloudflared-linux-amd64.deb

If cloudflared is installed, run:

cloudflared tunnel --url http://localhost:11434

You'll get a URL such as:

https://xxxxx.trycloudflare.com

## Start the tunnel

Now run:

cloudflared tunnel --url http://localhost:11434