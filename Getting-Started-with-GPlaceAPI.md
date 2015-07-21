These are the step-by-step instructions.

## Step 1: Download CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Objective-C, which automates the process of integrating third party library in your projects.

For using CocoaPods, you will need to install it first. Open the Terminal app fire below commands.

    $ sudo gem install cocoapods
    $ pod setup

> Depending on your Ruby installation, you may not have to run as `sudo` to install the cocoapods gem.

## Step 2: Create a Podfile at your project directory

Project dependencies to be managed by CocoaPods are specified in a file called `Podfile`. Create this file in the same directory as your Xcode project (`.xcodeproj`) file:

    $ touch Podfile
    $ open -a Xcode Podfile

Once you have created Podfile, Copy and paste the following lines into the TextEdit window:  
    
    source 'https://github.com/CocoaPods/Specs.git'
    platform :ios, '7.0'
    pod 'GPlaceAPI', '~> 1.0.1'

## Step 3: Install Dependencies

    $ pod install

It will generate Xcode workspace file (`.xcworkspace`).

    $ open <YourProjectName>.xcworkspace

## Step 4: Use it!

At this point, everything's in place for you to start using GPlaceAPI. Just `#import` the headers for the classes you need and get to it!

## Next Steps

You can find even more steps like this one [on the wiki](https://github.com/Darshanptl7500/GPlaceAPI/wiki).