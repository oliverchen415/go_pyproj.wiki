Welcome to the go_pyproj wiki!

## Installation Guide

### Windows
1. If you're on Windows, a `.exe` file can be found in [Releases](https://github.com/oliverchen415/go_pyproj/releases). Download it to any folder, and copy the path, e.g. `C:\Users\<username>\Documents\go_pyproj`.
2. Open the Start menu and search for "environment variables". Click on "Edit the system environment variables", then "Environment Variables".
3. In "User Variables for <username>", scroll down to path and click "Edit...".
4. Click "New" and paste the path. Click "OK" until everything's closed.

Restart any terminals you have open. Now you can simply call `go_pyproj` from any location on your computer.

### MacOS/Linux
I don't own a Mac or a Linux machine (I have some issues testing out the created binaries in WSL), so you'll need to build the binaries yourself.

You'll only need `Go 1.13+`. Run `go build` on the source code to produce the correct binary for your OS. Just like the Windows instructions above, add the binary to your $PATH variable. You can look up the specifics, but in either case you'll need to edit a config file, e.g. `~/bashrc`. 

Add `export PATH="your-dir:$PATH"` to the last line of the file, where `your-dir` is the directory you want to add.

### go get
Alternatively, if you already have Go, you can run
```
go get github.com/oliverchen415/go_pyproj
```
This will download the files to your $GOPATH. On my system, I can find the files at
```
$GOPATH\pkg\mod\github.com\oliverchen415\...
```
Then you can run `go build` or `go install`.