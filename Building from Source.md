### Using the Command Line

#### Windows

1. Create file *.sublime-package-dev* in your `%USERPROFILE%` directory with the following line:  
`global-win installed-packages C:\Path\to\your\sublime\Installed Packages`
2. Run `.\bin\Publish.ps1`

`.dist/Vintageous.sublime-package` should be copied to your `Installed Packages` folder automatically.

#### Linux

1. Run `./build.sh`

`.dist/Vintageous.sublime-package` should be copied to your `Installed Packages` folder automatically.

#### OS X

See Linux section.

### Using Sublime Text

#### All

Alternatively, you can run the build script as a build system by selecting
**Tools | Build System | Vintageous** from the main menu, then pressing <kbd>F7</kbd>.