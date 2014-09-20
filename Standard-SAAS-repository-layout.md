SAAS application repositories (team-specific repositories that contain actual programs, not shared libraries) all follow a standard layout. This layout is documented here.

## Repository file tree

```
$teamnumber
|- (+) Libraries
|- Autonomous
|- Documentation
|- Teliop
|- Testing
|- Utilities
|- .editorconfig
|- .gitmodules
|- COPYING
|- README.md
```

## Detailed explanation

`Libraries` contains the standard SAAS robotics libraries. The `(+)` indicates that it is a [Git submodule][1]. `Autonomous` contains all the programs that might be used during the autonomous period of the game. `Teliop` contains all the programs that might be used during the teli-operated portion of the game. `Documentation` contains any repository-specific documentation that has been deemed to be useful. `Utilities` contains miscellaneous tools that might be useful - for example, a program to raise an arm that cannot be raised manually without damaging gears. `.gitmodules` is a file that Git uses to track information about submodules (namely, the libraries submodule). `.editorconfig` is an [EditorConfig][2]-compliant file ([here][3] is an example of what it should contain). `COPYING` contains the full text of the [GNU GPL, version 2][4]. `README.md` is optional and contains general-purpose information on the repository. Teams are strongly encouraged to create this file and populate it, even with some prewritten boilerplate (here is the [example boilerplate for 6157][5]).

 [1]: https://github.com/saasrobotics/Libraries/wiki/Adding-the-SAAS-libraries-to-your-repository
 [2]: http://editorconfig.org/
 [3]: https://github.com/saasrobotics/6157/blob/f36dba377368458e45f7b46ebb0319480d66ad97/.editorconfig
 [4]: https://www.gnu.org/licenses/gpl2.txt
 [5]: https://github.com/saasrobotics/6157/blob/f36dba377368458e45f7b46ebb0319480d66ad97/README.md
