Create a QtQuick application that will show system data to the user. The application should be for 
the Ubuntu operating system.<br/>
Upon opening the application user shall be able to see the following system information:
QtQuick application to show below system data automatically 
• CPU load
• Number of threads and processes
• Available memory & memory used
• Disk info – total, available, used
All data showed on screen should be updated automatically.


system data collection : 

1. CPU data : couldn't find QT API so used System "Top" command to capture CPU load (100-idle-waiting)
2. for Total thread and process "ps" system command used 
3.memory information "/proc/meminfo"
4.disk info using QT QStorageInfo

 
 