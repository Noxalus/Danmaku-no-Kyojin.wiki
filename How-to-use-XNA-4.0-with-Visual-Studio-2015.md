**Rejoice XNA on VS2015 is completely possible**
***
Just download the XNA Game Studio 4.04 release for VS2013 from http://msxna.codeplex.com and FOLLOW INSTALL INSTRUCTIONS IN ORDER!!
Then follow these instructions on the SO post
http://stackoverflow.com/questions/28008970/how-to-install-xna-in-visual-studio-2015-preview
XNA VS2015 FTW
***

**Unfortunately, you have to install Visual Studio 2010 (download VS2010 C# Express [here](http://download.microsoft.com/download/4/9/3/493D82B1-363D-4954-A87D-C4B7C5A1C895/vcs_web.exe)) :disappointed:**

***

1. First, install [XNA Game Studio 4.0](http://download.microsoft.com/download/E/C/6/EC68782D-872A-4D58-A8D3-87881995CDD4/XNAGS40_setup.exe) (on _Windows 10_, you need to install [Games For Windows Live](http://download.gfwl.xboxlive.com/content/gfwl-public/redists/production/gfwlivesetup.exe) before).

2. Copy the XNA Game Extension from Visual Studio 2010 to Visual Studio 2015 using (the following command may vary if your installation path is not the default one):
`xcopy /e "C:\Program Files (x86)\Microsoft Visual Studio 10.0\Common7\IDE\Extensions\Microsoft\XNA Game Studio 4.0" "C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\Extensions\Microsoft\XNA Game Studio 4.0"`

3. Then, open the file **extension.vsixmanifest** in the latter directory

4. Upgrade the Supported product version to match the new version. 
Change `<VisualStudio Version="10.0">` by `<VisualStudio Version="12.0">`.

5. You may have to run the command to tells Visual Studio that new extensions are available. If you see an *access denied* message, try launching the console as an administrator.

`"C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe" /setup`