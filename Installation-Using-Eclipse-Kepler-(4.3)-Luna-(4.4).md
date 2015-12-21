These installation instructions apply to the Eclipse [http://www.eclipse.org/kepler/ Kepler (4.3)] and [http://www.eclipse.org/luna/ Luna (4.4)] IDEs. See "[[Installation Using Eclipse]]" for instructions for current versions or [[Command Line Installation]] for alternative instructions using command line tools only.

====Prerequisites====
You need:
{|
!colspan="3"|Software 
|-
| GCC (on Windows e.g. part of [http://www.mingw.org MinGW]) || required || see [[Windows: Installation and Configuration of MinGW]]
|-
!colspan="3"|Eclipse Plug-Ins
|-
| Git or SVN team provider || required ||
|-
| [http://www.eclipse.org/cdt/ CDT (C/C++ Development Tooling)] || required ||
|-
| [https://www-docs.tu-cottbus.de/kommunikationstechnik/public/updatesite dLabPro Plug-In] || optional ||
|}

====Project Setup====
=====1. Set/Modify Environment Variables=====
{|
| <tt>MACHINE</tt> || optional
| unique identifier of the machine type (e.g. "x86_win64"); useful if the workspace is located on a network drive and you compile for different machines
|-
| <tt>DLABPRO_HOME</tt> || optional
| dLabPro home folder <tt>&lt;workspace_loc&gt;/dLabPro</tt>
|-
| <tt>PATH</tt> || recommended
| add the dLabPro binary folder <tt>&lt;workspace_loc&gt;/dLabPro/bin.release</tt>
|}
=====2. Check-out=====
Using Git (2a) - ''or'' - SVN (2b):

======2a) Git======
* in Eclipse: Window / Show View / Other...
** select Git / Git Repositories
** <code>Ok</code>
* Git Repositories view
** Clone a GIT repository
* Source Git Repository page
** URI: https://github.com/matthias-wolff/dLabPro.git
** enter GitHub credentials
** <code>Next></code>
* Branch Selection page
** uncheck everything but "master"
** <code>Next></code>
* Local Destination page
** Directory: &lt;workspace_loc&gt;/dLabPro
** <code>Finish</code> 
* in Eclipse: File / New / Project...
* proceed with 3.

======2b) SVN======
* in Eclipse: File / New / Project...
** SVN / Project from SVN
** <code>Next></code>
* Enter Repository Location Information page
** URL: https://github.com/matthias-wolff/dLabPro
** enter GitHub credentials
** <code>Next></code>
* Select Resource page
** URL: https://github.com/matthias-wolff/dLabPro'''/trunk'''
** <code>Finish</code>
* Check Out As page
** select: Check out as a Project using the New Project Wizard
** <code>Finish</code>
* proceed with 3.

=====3. Configure the CDT Project=====
* Select a wizard page
** select: C/C++ / C Project
** <code>Next></code>
* C Project page
** Project name: dLabPro
** Project type: Executable / Empty Project
** Toolchains: Linux GCC, MinGW GCC, or any other appropriate
** <code>Next></code>
* Select Configurations page
** uncheck: Debug
** <code>Finish</code>
* Project / Properties / C/C++ Build / Manage Configurations...
** Rename "Release" to "Makefile"
** <code>Ok</code>
* Project / Properties / C/C++ Build / Tool Chain Editor 
** Current Builder: Gnu Make Builder
** <code>Ok</code>
* Project / Properties / C/C++ Build 
** uncheck: Generate Makefiles automatically
** Build Directory: ${workspace_loc:/dLabPro}/
** <code>Ok</code>

=====4. Add Build Targets=====
* for full build:
** open dLabPro/Makefile
** in the outline view right-click the entries CLEANALL, DEBUG, and RELEASE and select "Add make Target"
* for incremental builds (optional):
** Make Target view
*** make sure that tool button "Hide Empty Folders" is unchecked
*** right-click tree item dLabPro/programs/dlabpro, select "New..." and create make targets CLEANALL, DEBUG, and RELEASE
*** optionally: repeat the last step for the tree items dLabPro/programs/dcg and dLabPro/programs/recognizer

====Build====
* Make Target view
** full build: double-click tree item dLabPro/CLEANALL, dLabPro/DEBUG, or dLabPro/RELEASE
** incremental build: double-click tree item dLabPro/dlabpro/DEBUG or dLabPro/dlabpro/RELEASE
