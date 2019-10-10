This page may be used to build and install the Khronos Group's glTF-Validator tool, used to validate glTF 2.o assets.

# Resources

* Github Source: https://github.com/KhronosGroup/glTF-Validator

# Dependencies

## Install Dart SDK

Download the Dart SDK from [here](https://dart.dev/tools/sdk/archive#dev-channel).

Extract the Dart SDK contents (in ~/Projects):

`$ unzip dartsdk-linux-x64-release.zip`

Add Dart SDK bin folder to your PATH:

`$ export PATH=~/Projects/dart-sdk/bin`

Add packages bin folder to your PATH (~/.pub-cache/bin):

`$ export PATH=~/.pub-cache/bin:$PATH`

Test dart by using:

`$ dart --version`

You should see something like:

> Dart VM version: 2.5.2 (Tue Oct 8 16:17:11 2019 +0200) on "linux_x64"

# Detailed Build Instructions

## Download glTF-Validator Source

Download the source into your workarea:

`$ git clone https://github.com/KhronosGroup/glTF-Validator.git`

## Retrieve Dependencies

From the repository root folder, run

```
$ cd glTF-Validator
$ pub get
```

to get dependencies.

## Install glTF-Validator

Run

`$ pub global activate --source path ./`

to add _gltf_validator_ executable to your PATH.

# Usage

```
Usage: gltf_validator [<options>] <input>

Validation report will be written to `<asset_filename>_report.json`.
If <input> is a directory, validation reports will be recursively created for each glTF asset.

Validation log will be printed to stderr.

Shell return code will be non-zero if at least one error was found.
-r, --[no-]validate-resources    Validate contents of embedded and/or referenced resources (buffers, images).
-p, --[no-]plain-text            Print issues in plain text form to stderr.
-a, --[no-]all-issues            Print all issues to plain text output.
-c, --config                     YAML configuration file with validation options. See docs/config-example.yaml for details.
```