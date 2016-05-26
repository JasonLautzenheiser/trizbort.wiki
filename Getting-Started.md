## Windows

## Mac / Linux
You can run [Trizbort](http://www.trizbort.com/) on Mac/Linux using [Wine](https://www.winehq.org/) with some help from [Winetricks](https://wiki.winehq.org/Winetricks) the following has been tested on OS X el Capitan:

1. Download and install Wine from [Winehq.org](https://www.winehq.org/download)
2. Download and install [winetricks](https://wiki.winehq.org/Winetricks)
 - I highly reccomend installing both globaly on the system
3. Download and install [cabextract](http://www.cabextract.org.uk/)
 - For example by running `$ brew install cabextract`
3. Run `$ winetricks install dotnet45` and follow the instructions
 - If i don't missmind, .NET 3.0 installer will hide in the background, double click on its logo in the top right corner of the menulist of OS X to bring it back and finish the installation
4. Download [Trizbort](http://www.trizbort.com/), unzip and doubleclick on it to run.
 - Or run it via CLI by running the wine application and in the terminal that appears run `$ wine 
PATH/TO/Trizbort.exe`