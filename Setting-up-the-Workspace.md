# Setting up the Workspace

Before starting, you may want to familiarize yourself with the getting started wiki pages on the Terasology github site.  
* [Developing Modules](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules)

Please get the Terasology source and plunk it on your hard drive somewhere. For more information on how to do so, please refer to the [Preparing an Engine Workspace] (https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace) guide

To create your new module via the command line of your Terasology project folder, run `gradlew createModuleSnakeTournament` (UNIX OS) or `./gradlew createModuleSnakeTournament` (Windows OS). This will create the folder structure you need to get started creating a module. The folder named 'SnakeTournament' and will be located in `Terasology/modules`, and will also contain have the basic structure of a module already created for you.

Inside your 'SnakeTournament' file, you will find `module.txt`. Adjust `module.txt` so that it reflects the module you will be making.

To activate Git for your new module, navigate to the 'SnakeTournament' folder (`cd modules/SnakeTournament`) and run `git init`.

To connect your module to GitHub, you have two options

1. Ask a project staff member to create a module repository under the [Terasology organization on GitHub](https://github.com/Terasology) and grant you access

2. Create your own module repository on your personal GitHub account.

Upon having you GitHub module repository set up, while in `modules/SnakeTournament`, run `git remote add origin https://github.com/[USERNAME]/SnakeTournament`, with [USERNAME] replaced by 'Terasology' (if you went with the first option) or your personal GitHub account name (if you went with the second option).

Then, we need to create the project file for IntelliJ using:
`gradlew idea` (UNIX OS) or `./gradlew idea` (Windows OS). To open the file in IntelliJ, run IntelliJ, selected 'Open,' then open the 'Terasology.ipr' file, which will be located in your Terasology folder (where you saved your Terasology source).
