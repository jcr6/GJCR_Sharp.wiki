# Welcome to the GJCR_Sharp wiki!

In short... GJCR6 was set up in order to have a quick tool in which I can analyze existing JCR6 and extract data if I needed to. It was never meant to be as functional as WinZIP or anything like that. This version is now being shared with the public. 

## What is JCR?

JCR stands for "Jeroen's Collected Resources", and is basically just a packer packing all files I need for the games I create. JCR and I go a long way, as JCR1 was developed in the late 1980s in Turbo Pascal, back then as JBCODE and JCR2 can also be seen as such although the differences were small. Which would later become more advanced as NCODE which was technically JCR3. JCR4 was the first JCR version to carry the name JCR and the system would carry the name ever since. Emphasis was also moved a bit. Where JCR1,2 and 3 were also encrypters using special codes to encrypt some data (hence the original name), I now was more focusing on just packaging together. I guess I got older and less paranoid. As a result when JCR5 was set up, I decided to put it into the open source. My most notable games created with JCR5 are Scyndi's Forest Quest and The Secrets of Dyrt. I also added the zlib compression algorithm to it which was provided by the BlitzMax language. Although JCR5 lacked some important functions, which most of all showed when I was created Dyrt. I didn't want to 'damage' the JCR format more, and thus I wanted to set up everything from the start with a new system that was by far more flexible and so the concept for JCR6 was born, originally set up in Python, later translated to BlitzMax, Go and C#. JCR6 is completely modular allowing it to read WAD files just as easily. WAD was a system I analyzed as a teen, and it helped me to enlarge my visions for JCR. Now JCR6 can also handle ANY compression method as long as there are drivers written for it. Where the BlitzMax version only supported zlib, the C# version also supports lzma and in Go it can handle zlib, lzw and lzma (and flate which is technically just another version of the zlib method in a kind of way). 

# How to use it?

The interface speaks for itself. Just load a JCR file and GJCR will list it out and you can view its contents. It has a text viewer for script and text based files. A picture viewer for images. When it can find mplayer, it can use that to play audio files, and everything else is displayed in HEX codes. Extracting is possible (please keep copyright notices in mind!)

# Code dependencies and how to compile it?

In order to compile, it's best if you act this way (explained from Unix providing you have mono and the C# compilers installed).
~~~shell
mkdir Tricky
cd Tricky
git clone https://github.com/Tricky1975/GJCR_Sharp GJCR
git clone https://github.com/Tricky1975/JCR6_Sharp JCR6
git clone https://github.com/Tricky1975/trickyunits_csharp TrickyUnits
cd GJCR
msbuild /p:Configuration=Release GJCR.sln
~~~
The GJCR.exe file (which is a .NET executable, and such run-able in Windows and in Unix systems with the help of Mono), will be created in the bin/Release directory

If you want to create a Mac application bundle you can after the "cd GJCR" step step do this
~~~shell
cd buildmac
./buildmac.sh
~~~
The GJCR.app bundle will be created accordingly.


# Dependencies

Aside from trickyunits and of course JCR6 itself (which are merged in the .exe file so those are no longer dependencies once the compilation is compete) the next dependencies are required
- Mono.Posix
- GTKSHARP
- MPlayer (only to play audio files. GJCR will run without it).


