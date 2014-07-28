### Windows

1. Create file *.sublime-package-dev* in your ^%USERPROFILE%` directory with the following line:  
`global-win installed-packages C:\Path\to\your\sublime\Installed Packages`
2. Run `.\bin\Build.ps1`
3. Copy `.dist\Vintageous.sublime-package` to your `Installed Packages` folder

### Linux

1. Run `./build.sh`
2. Copy `.dist/Vintageous.sublime-package` to your `Installed Packages` folder

### OS X

See Linux section.

### All

Alternatively, you can run the build script as a build system by selecting
**Tools | Build System | Vintageous** from the main menu.