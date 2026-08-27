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

`Ctrl + A, then D`



## Inside screen, run following commands:
-------------
curl -fsSL [https://ollama.com/install.sh](https://www.youtube.com/redirect?event=video_description&redir_token=QUM4Zm9rU0U5c2tTZC1LTDZXa21MTFZSMDJIWXxBR3JiS2FsSUNycWJoVy1tQ1Q1bHNJUm9tMTFBcTloN0t0aWdTcExlcFZ2OTVqS0s2clY2dlpQUnBwdFlGMzVXaDAzWHJISFVyQVZVTTJpZ0EzWEtrd01abnZwWUh2RjdBQXRN&q=https%3A%2F%2Follama.com%2Finstall.sh&v=_FEjmbK8O2A) | sh
ollama serve

## Outside screen, on main terminal, run following command:
--------------
ollama pull qwen3.5:9b
ollama run qwen3.5:9b --verbose
----------------------------------------------------------------------------v