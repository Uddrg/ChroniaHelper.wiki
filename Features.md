# Custom 'Climb' text

Now with ChroniaHelper, you can customize your "Climb" text on the chapter panel by doing as follows:

Say, you placed your map bin file in `Maps/MyName/MyMap/somename.bin`, and maybe you have `somename-B.bin`, or `somename-C.bin` etc.

Now if you wanna customize the "Climb" text, put this into your Dialog file:

```
chroniahelper_climbtext_MyName_MyMap_somename=My Climb Text
chroniahelper_climbtext_MyName_MyMap_somename_B=My Climb Text for B Side
chroniahelper_climbtext_MyName_MyMap_somename_C=My Climb Text for C
```

Then you'll find your "Climb" text on the chapter panel replaced!

# Loenn Plugins

Chronia now provides some QoL plugins for Loenn, which is disabled by default

## Instructions

Open Loenn, find **Edit - Path Converter** and enable the options you are interested in

Find a file that's in the right mod structures in your File Explorer, like a decal or a sprite image for jumpthru or maybe a booster

Hit **Ctrl + Shift + C** to copy its path

And then, get back to Loenn, go to "selection" panel and hit **Ctrl + V** to paste it, and voila, magic happens~

Currently there are 4 options,

1. Convert a decal path to decal, if selected foreground or background decal in selection options, the path will be converted into foreground and background declas

2. Convert a jumpthru file path to vanilla jumpthru

3. Convert a booster file path into a ChroniaHelper Custom Booster

4. Convert a spinner file path into a ChroniaHelper Seamless Spinner

5. Convert a spikes path into a vanilla spikes

6. Convert a spikes path into a ChroniaHelper Multi-featured Spikes