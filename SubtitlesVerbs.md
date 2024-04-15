Until I have time to write something more useful...

The configuration file "--FSTB-SubtitleGeneratorConfig.json" that will be created when running '--FSTB-Installation.bat" should work as is.  
Except for one thing, `[PathToPurfview]` needs to be replaced.   
![Screenshot 2024-04-14 213214](https://github.com/Zalunda/FunscriptToolbox/assets/8295521/540b5ad9-0ee1-49c6-8375-7f1cf1cf44f5)

The best way is to install [subtitleedit](https://www.nikse.dk/subtitleedit) and configure Purfview inside it:  
![Screenshot 2024-04-14 205652](https://github.com/Zalunda/FunscriptToolbox/assets/8295521/189afe7d-1a7f-4d80-8c00-85ff97f2ce95)
![Screenshot 2024-04-14 212255](https://github.com/Zalunda/FunscriptToolbox/assets/8295521/957ebf56-b455-411c-a5c5-c41abc60a2e4)

Once done, you'll find the Purview-Whisper application in the folder `[PathToSubtitleEdit]\Whisper\Purfview-Whisper-Faster`. Put the full path
of the application in "--FSTB-SubtitleGeneratorConfig.json".  
The advantage of doing it like that is that you'll share the same application and models between both applications.

[[SubtitleGeneratorConfig]]

