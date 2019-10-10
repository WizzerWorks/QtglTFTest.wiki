This page provides information for building and using the QtglTFTest application.

# glTF Resources

glTF™ (GL Transmission Format) is a specification for the transmission and loading of 3D scenes and models by applications.

* Khronos Web Site: https://www.khronos.org/gltf  
* glTF 1.0 Specification: https://github.com/KhronosGroup/glTF/tree/master/specification/1.0
* gltTF Sample Models: https://github.com/KhronosGroup/glTF-Sample-Models

# Dependencies

## Build QtglTF widget

The QtglTFTest application is dependent on the [QtglTF](https://github.com/WizzerWorks/QtglTF) widget. Instructions for building and installing QtglTF can be found [here](https://github.com/WizzerWorks/QtglTF/wiki).

## Build glTF-Validator

glTF validation is done via the Khronos Group [glTF-Validator](https://github.com/KhronosGroup/glTF-Validator) tool. Instructions for building and installing glTF-Validator can be found in the README.md file. Detailed instructions have been captured on the [glTF-Validator Build Instructions](https://github.com/WizzerWorks/QtglTFTest/wiki/glTF-Validator-Build-Instructions) wiki page.

### Install Dart SDK

Download the Dart SDK from [here](https://dart.dev/tools/sdk/archive#dev-channel).

Extract the contents (in _~/Projects_):

`unzip dartsdk-linux-x64-release.zip`

Add Dart SDK bin folder to your PATH:

`export PATH=~/Projects/dart-sdk/bin`

Add packages bin folder to your PATH (_~/.pub-cache/bin_):

`export PATH=~/.pub-cache/bin:$PATH`

Test dart by using:

`dart --version`

You should see something like:

Dart VM version: 2.5.2 (Tue Oct 8 16:17:11 2019 +0200) on "linux_x64"

# Generating Documentation

Instructions for generating HTML documentation can be found on the [Generating HTML Documentation](https://github.com/WizzerWorks/QtglTFTest/wiki/Generating-HTML-Documentation) wiki.
