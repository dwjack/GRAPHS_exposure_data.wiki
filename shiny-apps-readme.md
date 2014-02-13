#### PREPARING TO RUN THE MICROPEM AND/OR LASCAR FILE PROCESSING APPS ####

The MicroPEM and Lascar Processing apps are built with the package “shiny” for R. To run them, you will need:

1) The folder for the MicroPEM or Lascar Processing app (containing “server.R” and “ui.R” files), saved to your computer

2) A working installation of R

3) The following R packages:

* shiny
* ggplot2
* xts 
* zoo
* plyr
* scales
* lubridate

To install the packages, enter this code in R:

> install.packages(c("shiny", "ggplot2", “xts”, “zoo”, “plyr”, “scales”, “lubridate”))



#### RUNNING THE APP ####

You will need to load the package “shiny” before running the app. Do so by entering this code in R:

> library(shiny)

Next, change the command below to reflect the filepath to the folder on your computer, then run the command below in R to launch the app in your default internet browser:

> runApp(“filepath/to/folder”)



#### ENTERING INFORMATION INTO THE WEB BROWSER ####

Follow the instructions on the screen to enter the required information, and lastly choose a file to upload and process. Note:

* Time information must be entered in 24-hour (military) time: 4am would be entered as 04:00, and 4pm as 16:00. 
* After selecting the file to upload, it may take a minute before any output shows up while the app processes the file.
* Output is viewable in the webpage and also saved to your computer as pdf and csv files. In the case of the MicroPEM app, the saved files include a few additional plots beyond those displayed in the web viewer. 


#### RUNNING THE APP AGAIN ####

To run the app again, either:
1) Refresh the webpage, or
2) Return to R and hit the “escape” key to exit the app. Run the “runApp” command again.