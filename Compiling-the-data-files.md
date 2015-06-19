Compiling the data files depends upon which operating system you are on. I have two machines, one running Windows and the other is a mac. 

## Compiling on Windows
On windows I have a simple batch file that sits in the root of the "AC HL Data Files" directory

`for /r %%f in (*.xml) do type "%%f" >> acthCth.user`

This is running through the folders, pulling out all the xml files and pumping them into the file acthCth.user. 

## Compiling on a Mac
On the Mac, I've set up an automator task that does pretty much the same thing. [This is over here](https://github.com/endtransmission/herolab/blob/master/osXBuildFileWorkflow.zip).

