The recommended way to start development on Autoreduction is to use [Visual Studio Code](https://code.visualstudio.com/).

The steps below assume you have done [checkout](https://github.com/ISISScientificComputing/autoreduce/wiki/Checkout), [installation](https://github.com/ISISScientificComputing/autoreduce/wiki/Installation) and the [setup](https://github.com/ISISScientificComputing/autoreduce/wiki/Setup).

## Opening the workspace
The repository contains some pre-set settings for the AR workspace. To open those inside VSCode do `File > Open Workspace > Select autoreduce.code-workspace`.

This should give you some recommended extensions, if nothing pops up, go to the extensions tab. The list of recommended extensions is contained in `.vscode/extensions.json`.

## Starting debugging
To start a debugging session you need to go to the Run tab, and select the configuration you want:

![image](https://user-images.githubusercontent.com/9135965/109947885-b4e75280-7cd1-11eb-8f4a-bc61b55a011e.png)

Afterwards you can put breakpoints in the code, and they should get triggered. Note that if you want the queue listener and the web app you'll have to start 2 debugging sessions.