# Convert to C# - Research and Results
## Research

There appears to be a number of free tools available online for
converting code from VB.NET to C#. 

### In-Browser Tools

A quick Google search reveals that there are a number of in-browser tools
for converting the raw code between VB.NET and C#. For example, there is:


* The [Mind Fusion] (https://www.mindfusion.eu/convert-cs-vb.html) converter.
* The [Telerik Code Converter] (http://converter.telerik.com/).


Both of them appear able to convert in both directions.

### Downloadable Tools

Similarly, there are a number of free conversion tools online that
can be downloaded, such as:


* [Tangible Software Solutions](https://www.tangiblesoftwaresolutions.com/download.html)
's converters. They have converters for both C# to VB.NET, and VB.NET to
C#, and a number of others involving Java and C++.
* [SharpDevelop Team](https://marketplace.visualstudio.com/items?itemName=SharpDevelopTeam.CodeConverter)
's converter for converting between C# and VB.NET. It seems like an
extension tool for Visual Studio 2017, and a reputable one at that. with
15,527 installs. It seems to be able to convert not just projects or
files, but also highlighted snippets of code.


I think I'll settle for SharpDevelop's Visual Studio 2017 extension.
It seems the easiest, merely being an extension of Visual Studio, and
more flexible than Tangible Software Solutions' converters.

## Testing

I downloaded and tinkered with SharpDevelop extension, but for some reason
it did not want to convert the highlighted code to C#, nor the file as
a whole.


I instead switched to the Telerik Code Converter and pasted the VB.NET
code in the text area; it did convert the code from VB.NET to C#. I think
I'll stick with this tool for the rest of the code and paste its output
into new .cs files.

## Results

Completed the code conversion using Telerik Code Converter. The only
issue it had was converting the file SeaGrid.vb; for some reason it
threw an error. Got around that by converting that file using another
in-browser code converter at 
[CarlosAg.net](https://www.carlosag.net/tools/codetranslator/).


Building the project after finishing the conversion, the terminal picked
up a number of errors in the code; turns out the conversion tool declared
each const as a "static const", which Visual Studio 2017 didn't like. 
Went through and cleaned that up. 


Furthermore, the secondary converter used for SeaGrid.vb had an issue where
a number of methods wound up outside the bounds of the class, so that
also had to be cleaned up before the program could be built. As a side note,
the class DummyClass was also missing its return type declaration, so
that needed to be cleaned up as well (I assumed it was a void method).


Aside from that, there were a couple more code errors to fix in Player.cs,
and the terminal had a warning about AIPlayer.cs. Those still need to be
fixed. The above errors exempted, all straightforward errors have been
rectified.