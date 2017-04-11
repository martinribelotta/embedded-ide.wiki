# Usage of Embedded-IDE

![image](https://cloud.githubusercontent.com/assets/692175/24923707/c839df9e-1ec8-11e7-8594-173c6ca9076a.png)

## Principes of operation

Embedded-IDE is based on Makefile system and other command line tools common in unix development such as diff, patch, ctags and clang.

The program is basically an editor with tabs and file navigator. Additionally, the IDE provide a target discover for Makefile project and target trigger view.

The main windows is composed by:
  - Project toolbar: with project related basic actions and main menu
  - Project explorer: File viewer with root in Makefile directory
  - Target Viewer: List of relevant targets of current Makefile
  - Editor Window and Editor tool: Tab viewer with code editor based in QScintilla
  - Console log view: Console output of makefile commands

![image](https://cloud.githubusercontent.com/assets/692175/24924539/8255b63a-1ecb-11e7-83ef-096cca2adb44.png)

