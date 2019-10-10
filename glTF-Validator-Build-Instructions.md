This page may be used to build and install the Khronos Group's glTF-Validator tool, used to validate glTF assets.

# Resources

* Github Source: https://github.com/KhronosGroup/glTF-Validator

# Dependencies

## Install Dart SDK

Download the Dart SDK from [here](https://dart.dev/tools/sdk/archive#dev-channel).

Extract the Dart SDK contents (in ~/Projects):

`unzip dartsdk-linux-x64-release.zip`

Add Dart SDK bin folder to your PATH:

`export PATH=~/Projects/dart-sdk/bin`

Add packages bin folder to your PATH (~/.pub-cache/bin):

`export PATH=~/.pub-cache/bin:$PATH`

Test dart by using:

`dart --version`

You should see something like:

> Dart VM version: 2.5.2 (Tue Oct 8 16:17:11 2019 +0200) on "linux_x64"

# Detailed Instructions

## Download glTF-Validator Source

Download the source into your workarea:

`git clone https://github.com/KhronosGroup/glTF-Validator.git`

## Retrieve Dependencies

From the repository root folder, run

`cd glTF-Validator
 pub get`

 to get dependencies.
