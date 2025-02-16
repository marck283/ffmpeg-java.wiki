# Introduction
This library was created to help other Java programmers deal with the issues of running FFmpeg inside a Java environment. Its use makes creating videos easier by using the functionalities provided by other libraries such as *Apache Commons Exec*, *Apache Commons CLI* and *Google GSON* in order to execute the correct processes and parse JSON files. In order to allow the underlying operating system to better manage the usage of its resources, this library allows the programmer to set a timeout for each process.
 Once the timeout has expired, the process will be terminated and the program must be restarted.

This library currently allows the user to create an image starting from:
1. a Base64-encoded image;
2. a string of text describing the image the user wants.

The resulting image can then be modified by adding some lines of text. These lines of text must be specified in the JSON input file by means of a JSON array called *stats*.

It also allows the user to:
1. create a video by mixing images and audio files and by concatenating already existing videos with one another;
2. transcode videos;
3. perform transitions.

# How to install the library
This library requires FFmpeg to be installed on the Operating System, however the installation differs much between the different OSs existing on the market.

## Linux installation
Linux users can install FFmpeg by typing `sudo apt install ffmpeg` in a terminal window, or by compiling the existing sources. Follow the provided guidelines in order to correctly compile FFmpeg for the Operating System you are using. Such guidelines can be found [here](https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu) (for Ubuntu-like systems) or [here](https://trac.ffmpeg.org/wiki/CompilationGuide/Centos) (for CentOS-like distributions).

## Windows installation
FFmpeg can be installed on Windows by using *vcpkg*. This way, the sources given in this repository can be compiled using CMake because VCPKG will download specific files that allow CMake to find the FFmpeg binaries. See [here](https://trac.ffmpeg.org/wiki/CompilationGuide/vcpkg) to know how to compile FFmpeg on Windows.

However, care should also be exercised should the user need to compile the C and C++ sources given with this library. To solve this problem, follow the proper guidelines to know how to compile those source files with any of the compilation or build systems already available.

# How does the library work

## Audio creation

## Video creation

## Track merging

## Transitions

# Known issues
We are currently experiencing issues with the MP4 container on Ubuntu 24.04 while using the MPV video player. These issues arise from the fact that there is no proper option to synchronize audio and video in FFmpeg that allows the audio track to start at specific timestamps.
