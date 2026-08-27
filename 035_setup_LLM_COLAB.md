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
curl -fsSL [https://ollama.com/install.sh](https://www.youtube.com/redirect?event=video_description&redir_token=QUM4Zm9rU0U5c2tTZC1LTDZXa21MTFZSMDJIWXxBR3JiS2FsSUNycWJoVy1tQ1Q1bHNJUm9tMTFBcTloN0t0aWdTcExlcFZ2OTVqS0s2clY2dlpQUnBwdFlGMzVXaDAzWHJISFVyQVZVTTJpZ0EzWEtrd01abnZwWUh2RjdBQXRN&q=https%3A%2F%2Follama.com%2Finstall.sh&v=_FEjmbK8O2A) | sh
ollama serve

## Outside screen, on main terminal, run following command:
--------------
ollama pull qwen3.5:9b
ollama run qwen3.5:9b --verbose
----------------------------------------------------------------------------v