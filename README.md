# CodeAnalyzer_releases
Releases of CodeAnalyzer application

How this app can help you?
It helps you to analyze and understand include files and dependency and re-organize your code

For myself I prefer modular architecture (better then monolithic, but take less resources then SOA or microservices) for modular architecture and especially if you care about cross-platform code you need to analyze al dependencies in your project.

This application CAN NOT help if you have implicit dependencies, if they are solved through the linker like implicit function declaration.
Use flag [-Wimplicit-function-declaration] at the compilation stage and after use the app.

Languages for analyze
right now its realized for C and C++, because some another programming languages have modules by default.

Operation System support
right now I use it on Ubuntu 22.04, but it can work on various OS.

I don’t have plans about source code sharing because originally I made this app for myself, but I provide .deb (earlier versions) and .AppImage for latest versions

Time for analysis - depends on your project and machine...
for very big project/dependencies app can crash
regarding biggest analysis what got - it was for ~200 files and image was ~18 MBytes


##################################
#	How to run this app
##################################
For application you need to install graphviz:
sudo apt install -y graphviz

Download CodeAnalyzer.AppImage in preferred directory

change CodeAnalyzer.AppImage to run file
for example: chmod +x PathTo/CodeAnalyzer.AppImage

execute CodeAnalyzer.AppImage by double-click or cmd ./CodeAnalyzer.AppImage
