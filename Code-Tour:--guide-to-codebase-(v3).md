This page gives a guide to the codebase as found in the develop branch. This is the branch under active development.

## Folders

* **.github**: workflows for github actions and other github-related files

* **.vscode**: settings files for vscode

* **build**: stand-alone scripts to build different omics datasets

* **components**: all back-end logic and Shiny code 

* **data**: two random files

* **dev**: scripts related to golem and development utils

* **docker**: dockerfiles and shiny server/proxy files

* **extdata**: data from external databases or sources that are used in the app

* **lib**: internal data needed by the app

* **renv**: files related to renv

* **scss**: files related to scss

* **serverfonts**: files related to fonts

* **tests**: testthat testing infrastructure

* **tools**: random scripts and utils

## Anatomy of a Page/Tab

Each page (or, more correctly, tab) in the OmicsPlayground is essentially composed of three elements:

* An Inputs component (e.g., "UploadInputs") which contains the UI code for the sidebar. This code allows the user to interactively specify settings and inputs for the page.

* A UI component (e.g., "UploadUI") which contains the UI code for the main part of the page/tab. This code will display all figures, tables, and so on.

* A Server component (e.g., "UploadServer") which contains the server code for the page/tab. This code will run the back-end logic to actually create any figures, tables, etc from the combination of the available/given data and the user-specified inputs.

All of these three components are usually created in functions called XXInputs and XXUI (both in a xx_ui.R file), and a function called XXServer (in a a xx_server.R file). Those two files are then placed in a folder called "board.XX" and a sub-folder called "app".

