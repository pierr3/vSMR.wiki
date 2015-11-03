RIMCAS stands for **R**unway **I**ncursion **M**onitoring and **C**ollision **A**voidance **S**ystem, is a tool that monitors runways for you and highlights aircraft that are potentially on a collision course.

RIMCAS will change conflicting aircraft tag colour to the colour defined in the [vSMR settings file](https://github.com/pierr3/vSMR/wiki/Editing-the-Plugin-Settings-%28.json-file%29) (or alternativley display the text "ALERT" with the defined colour depending on what settings are selected):

![RIMCAS Conflict](https://dl.dropboxusercontent.com/u/14731896/ShareX/2015/04/2015-04-10_21-59-38.png)

To use RIMCAS:
* In the Alerts Menu **->** Conflict Alert ARR, select all the runways that should be monitored by RIMCAS for arrivals (meaning all arrival runways aircraft arrive on).
* In the RIMCAS Menu **->** Conflict Alert DEP, select all the runways that should be monitored by RIMCAS for departures (all runways that aircraft depart on).

  These runways should normally be automatically set by your selections in the EuroScope Active airport/runway selector dialog.


When an aircraft approaches an arrival runway for landing, a small popup will appear like so:

![RIMCAS Timer](https://dl.dropboxusercontent.com/u/14731896/ShareX/2015/04/2015-04-10_22-09-02.png)

The numbers on the left represent the numbers of seconds until the aircraft touches down. If an aircraft is on the runway, and an arrival is 30 seconds or less from landing, the aircraft will be highlighted in the list.
The numbers of seconds displayed before landing can be changed by changing the `short_timer` option in the [vSMR settings file](https://github.com/pierr3/vSMR/wiki/Editing-the-Plugin-Settings-%28.json-file%29).
