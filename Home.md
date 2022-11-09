Create a QtQuick application that will show system data to the user. The application should be for 
the Ubuntu operating system.<br/>
Upon opening the application user shall be able to see the following system information:<br/>
QtQuick application to show below system data automatically <br/>
• CPU load<br/>
• Number of threads and processes<br/>
• Available memory & memory used<br/>
• Disk info – total, available, used<br/>
All data showed on screen should be updated automatically.<br/>


system data collection : <br/>

1. CPU data : couldn't find QT API so used System "Top" command to capture CPU load (100-idle-waiting)<br/>
2. for Total thread and process "ps" system command used <br/>
3.memory information "/proc/meminfo" <br/>
4.disk info using QT QStorageInfo <br/>





UI : 



![image](https://user-images.githubusercontent.com/85761171/200819059-2e2a59b7-19d3-4034-9396-455253d7651b.png)



 
 