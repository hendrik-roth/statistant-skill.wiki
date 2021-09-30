# How to use Statistant

> **_NOTE:_**  you need a functional version of Mycroft (https://mycroft-ai.gitbook.io/docs/using-mycroft-ai/get-mycroft) and have installed Statistant
<br>

## Folder for files
Statistant is based on reading your files - that's why it's necessary to put your files in the subfolder "source_files" of the folder "statistant" because otherwise Mycroft isn't able to read your files. We recommend you to have clean data because if your data is not clean, it can lead to bugs or errors.<br>
The folder "statistant" is in your home directory and will be automatically generated as well as the subfolders. If you have no folder "statistant" after starting Mycroft for the first time, please create the folder by your own (Statistant will find the files in there, it's just important that it's named "source_files" and it's in the folder "statistant" in your home directory).

The reports or chart files are generated in the subfolder "results" of the folder "statistant". The subfolder "results" will be generated automatically too. If not, create the folder "results" as subfolder of "statistant".

## Asking Mycroft for statistics
After you have put your file in the "source_files folder", you can ask Mycroft available statistical calculations. It is important that the file has it's column name in the first row, otherwise you'll get not the output you want. Empty rows/cells or columns with different lengths after the "header" are allowed and should not lead to bugs. If you'd like to know what you will be able to ask, read the [interactions with Mycroft](https://github.com/hendrik-roth/statistant-skill/wiki/interactions) in the wiki.<br>
If you'd like to know which functions are recent available, read the wiki page for [recent features](https://github.com/hendrik-roth/statistant-skill/wiki/recent-features)


