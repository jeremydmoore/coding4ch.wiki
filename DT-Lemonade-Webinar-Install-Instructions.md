Thank you for signing up for Part 4 of the DT Lemonade Coding for Cultural Heritage Presentation

Please install Xcode and Xcode-Select before the presentation takes place so you are prepared to follow along and setup your Python development environment during the webinar.

All of the software to-be-installed below is either:
1. a commercial program included as part of macOS, but not installed by default
1. an open source program

### Prerequisites

1. You have administrative access to your system

This code is written for installation on macOS and has been tested on [[macOS 10.14.6 Mojave|https://github.com/jeremydmoore/coding4ch/wiki/DT-Lemonade-Webinar-Install-Instructions/_edit#macos-10146-mojave-instructions]] and [[macOS 10.15.4 Catalina|https://github.com/jeremydmoore/coding4ch/wiki/DT-Lemonade-Webinar-Install-Instructions/_edit#macos-10154-catalina-instructions]]. The assumption is that you do not have a development environment on your computer before beginning these steps (if you don't know what that means, then you're also good to go!); if you have previously installed or setup a development environment, then you may already completed these steps.


***

## macOS 10.14.6 Mojave instructions
### 1. Install [XCode](https://developer.apple.com/xcode/)
1. You will need to install XCode from the Apple's developer store as the version in the App Store no longer works on Mojave
   - **Latest Mojave version: 11.3.1**

2. Once you have installed XCode, open Terminal and accept the licenses by running the following (it will ask for your user's log-in password):
```
$ sudo xcodebuild -license
```
3. Press the `space` key as you read through the agreement, then type `agree` at the prompt.

### 2. Install XCode Select
1. Open Terminal and run the following (it may ask for your user's log-in password):
```
$ sudo xcode-select --install
```
2. A pop-up should appear asking you to click `Install` to install the command-line tools
3. When the software is installed you will receive a new pop-up that says so
4. Quit Terminal



***

## macOS 10.15.4 Catalina instructions
### 1. Install [XCode](https://apps.apple.com/us/app/xcode/id497799835?mt=12) from Apple's App Store
1. Once you have installed XCode, open Terminal and accept the licenses by running the following (it will ask for your user's log-in password):
```
% sudo xcodebuild -license
```
Press the `space` key as you read through the agreement, then type `agree` at the prompt, and press `return`

### 2. Install XCode Select
1. Still in Terminal, enter the following (it may ask for your user's log-in password):
```
% sudo xcode-select --install
```
2. A pop-up should appear asking you to click `Install` to install the command-line tools
3. When the software is installed you will receive a new pop-up that says so
4. Quit Terminal