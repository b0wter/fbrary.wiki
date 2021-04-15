To get started you need to create a library first. There is no dedicated command to create an empty library you simply add your first audio book and the library will be created automatically. This overview assumes that you store your audio books in the folder:
```
/home/tux/audiobooks
```
want to place your library file (named `library.json`) in the same folder and are also currently in that directory.
If you used `snap` to install `fbrary` you will need to replace `./fbrary` with `snap run fbrary` in the examples. Since Snaps are sandboxed you can only access files in your home folder and on removeable media. 
```
./fbrary -l library.json add frankenstein.mp3
```
You will be prompted to check the meta data of the audio book. Adding multiple books can be time consuming and there are two ways that `fbrary` supports adding more than one book. Let's assume that you have stored your books as signle files in a folder. Like this:
```
~/audiobooks/book_1.mp
~/audiobooks/book_2.mp3
~/audiobooks/book_3.mp3
~/audiobooks/book_4.mp3
...
```
To add all books at once use the `--files-as-books` parameter:
```
fbrary -l library.json add ~/audiobooks --files-as-books
```