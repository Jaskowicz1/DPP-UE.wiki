# Using DPP-UE in a dedicated server

Dedicated servers are a great way to host servers in Unreal Engine, but also a great way to keep your bot open 24/7 with DPP-UE! That is, however, if you have a host that is up 24/7.

You can see many dedicated server tutorials out there for Unreal Engine, but most fail to provide any information on troubleshooting, so I'll be instructing you how to build your dedicated server for your game!

**NOTE: You NEED Unreal Engine from Source (Not off Epic Games Launcher). You can download that via [this guide](https://docs.unrealengine.com/5.3/en-US/building-unreal-engine-from-source/). If you're on Linux, chances are you've already done this step. I will not guide you on installing source.**

## Creating the project

First, you'll need to create the actual project. You need to make a C++ project for this. Select the blank template and give it a name like `DPPTestingBot`. Then you hit `Create`!

![create_project](https://github.com/Jaskowicz1/DPP-UE/assets/46899449/67f03184-48fd-48b0-9295-db780f88915c)

## Adding the plugin

**NOTE: If you install the plugin from Unreal's Marketplace then you don't have to do this step.**

Once the project has loaded, you'll want to add DPP-UE to your `Plugins` folder (located where your project files are). Now, you'll need to open the project's SLN file and build the project.

## Making a quick test bot

Now, you want to go back into your project, go to `Edit->Plugins->Discord` and enable `DPP-UE`.

Then, create an empty map (we'll call it `TestMap`) and open it. Add some bot code into your TestMap (you can use the [first bot example](https://github.com/Jaskowicz1/DPP-UE/wiki/The-Basics#creating-your-first-bot) for this). Then, go to `Edit->Project Setings->Maps & Modes`. Hit the Advanced dropdown under `Default Maps` and change the `Server Default Map` to `TestMap`.

You also need to add `TestMap` in `Edit->Project Settings->Packaging`, hit the Advanced dropdown under `Packaging` and add your map to the `List of maps to include in a packaged build`. You can hit the three dots to locate the map file.

![map_packaging](https://github.com/Jaskowicz1/DPP-UE/assets/46899449/36fba8db-ec78-4537-a33f-e0ab04b2eb72)

I advise hitting Play in `TestMap` and making sure your bot comes alive!

## Preparing to make the Server

After making sure that your bot runs, go ahead and close your project. Then, navigate to your project's directory using the file explorer. Go to `Source` and duplicate the `DPPTestingBotEditor.Target.cs` file (If your project is named different, it will be `<PROJECT_NAME>Editor.Target.cs`. Name this file `DPPTestingBotServer.Target.cs`. Now, open this file with an IDE or text editor and change any instance of `Editor` to `Server`. It should look something like this:

```
public class DPPTestingBotServerTarget : TargetRules
{
	public DPPTestingBotServerTarget(TargetInfo Target) : base(Target)
	{
		Type = TargetType.Server;
		DefaultBuildSettings = BuildSettingsVersion.V4;
		IncludeOrderVersion = EngineIncludeOrderVersion.Unreal5_3;
		ExtraModuleNames.Add("DPPTestingBot");
	}
}
```

Now, save that and close it. Now you're going to need to build the binaries required to package a server.

### Windows

In the project's directory, open the .sln file (this will be name `<PROJECT_NAME>.sln`). You'll want to go ahead an switch the profile from `Development Editor` to `Development Server`. Then, hit `Build->Build Solution`.

### Linux

Open terminal and navigate to your project's directory. Once you're there, you'll want to do `make UnrealServer`. If this throws an error like `error: duplicate symbol: operator new(unsigned long)`, head to your project's directory again and delete the `Binaries` and `Intermediate` folder. Then, open the Project again. It may ask you to "remake the editor" (something about the Target file) but it'll only do a small compile so say yes. Then, open the project and follow the steps below.


Let your IDE/terminal compile all the binaries (this should be around 700-800, it may get bigger in the future). This can take a while!

## Actually making the server now

Open your project and navigate to `Platforms` (to the right of the Play button). From here, you can hover over your target platform (on Linux, be careful which type you select. You should ideally avoid the ARMv64 version unless you **really** need it) and select `DPPTestingBotServer` (it'll be the same name of the `target.cs` file you made). Now, you can select `Package Project` and select where you want to package the server to.

![package_config](https://github.com/Jaskowicz1/DPP-UE/assets/46899449/a3bbb7d0-6444-4ef9-8db7-1c1abbad1a8c)

This may also take a while to complete as it has to create new binaries.

### Linux Troubleshooting

At the moment, I constantly get the error `Failed to cook /Game/TestMap for platform LinuxServer. It imports class /Script/DppUE.ClusterObject, which is in a module that is not available on the platform.` when packaging for servers on Linux. This is something I am completely unsure of so, if you can find a fix, make a PR! Otherwise, you'll have to create linux dedicated servers from Windows using cross-compile.

## Bringing the bot online

Once the server has packaged, open up the directory where you built the server and create a shortcut of your exported file. You'll want to amend `-log` to the run command (on windows, this is `Target:`) and then hit `OK`. Then, you can run that and you should see your bot start!

![headless_bot](https://github.com/Jaskowicz1/DPP-UE/assets/46899449/5aab37d7-382f-4bf1-ba68-fcd1b578e500)

I hope this was helpful!