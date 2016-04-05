## 1. instal git

Download and install Git for Windows here https://git-scm.com/download/win and install it.


## 2. install cmake

Download cmake for Windows here https://cmake.org/files/v3.5/cmake-3.5.1-win32-x86.msi and install it.


## 3. install mingw

https://sourceforge.net/projects/mingw/files/latest/download

Select packages in MinGW Installation Manager **with class "bin"**:

Click "Basic Setup" and select for installation:

 * mingw32-base
 * mingw32-gcc-g++
 * msys-base

Click "All Packages" and select for installation:

 * msys-wget

Install selected packets by clicking menu "Installation" -> "Apply changes"

![mingw 01](screenshots/mingw1.png)


## 4. Add tools to path

Add to MinGW, Git and CMake utilites to PATH environment variable, this is required for install and work. Please note Git path must be *after* MinGW.

For 32-bit OS:
```
%USERPROFILE%\Application Data\ngrest\bin;C:\MinGW\bin;C:\MinGW\msys\1.0\bin;c:\Program Files\Git\bin;c:\Program Files\CMake\bin

```

For 64-bit OS:
```
%USERPROFILE%\Application Data\ngrest\bin;C:\MinGW\bin;C:\MinGW\msys\1.0\bin;c:\Program Files\Git\bin;C:\Program Files (x86)\CMake\bin

```

![mingw 02](screenshots/mingw2.png)


After changing PATH environment make sure it works: Press <Win>+R and type `bash`, terminal window must appear. 

![mingw 03](screenshots/mingw3.png)


Copy and paste (using context menu on the title bar) this one-liner to terminal:
```
for a in git cmake wget; do $a --version >/dev/null && echo "$a OK" || echo "$a FAILED"; done
```

You should see OK to the right of every tool:

![mingw 04](screenshots/mingw4.png)

If you see FAILED, please check PATH environment variable.

## 5. install ngrest

Copy and paste the line to the terminal window:

```
wget -qO- http://bit.ly/ngrest | bash
```

If nothing happen when you started this, try to remove `q` from `-qO-` option to see error log. If error related to sertificate you may try to disable certificate checking:

```
wget --no-check-certificate -qO- http://bit.ly/ngrest | bash
```

![mingw 05](screenshots/mingw5.png)


After installation is finished you can create new project: https://github.com/loentar/ngrest#create-a-new-project.
