System-wide binaries are installed in `/usr/local/bin`, with libraries in `/usr/local/lib` and C header files in `/usr/local/include`. 

We can't install directly to the `usr/local/` directories (for all users) as we do not have root access (permissions reserved for the system admin) and thus cannot write to these directly. So instead we make similar directories in `$HOME` (if the don't exist already). First we create the prefix directory:
```bash
mkdir ~/.local
```
And then the binary, header, and library directories:
```bash
mkdir ~/.local/bin ~/.local/include ~/.local/lib
```bash
To access any files in these directories (without explicitly referring to them with a full file path) they must be added to the appropriate search path. To do this, add the following to the file `.bash_profile`:
```bash
export PATH=$HOME/.local/bin:$PATH
export INCLUDE_PATH=$HOME/.local/include:$INCLUDE_PATH
export LIBRARY_PATH=$HOME/.local/lib:$LIBRARY_PATH
```
This prepends each directory to the appropriate list of searchable directories. These directories are where the software we compiler will end up.

 
```
./configure --prefix=$HOME/.local
make
make install
```
