_Dotify Studio isn't the only nor the first GUI implementing the Dotify API. Both the original Daisy Pipeline and Daisy Pipeline 2 support most of the API. So why is Dotify Studio needed?_

Compared to the Daisy Pipeline 2, Dotify Studio has a number of benefits:
 - It offers a seamless and interactive experience for the services provided by the Dotify API
 - It supports localization at a deeper level
 - Developers doesn't need knowledge of XProc (which isn't a very well known technology)

In addition, Dotify Studio can find features dynamically at runtime without the need for compile time configuration.

Both versions of the Daisy Pipeline uses static files to join conversion units into a complete conversion chain. This means that changes or additions to Dotify components may not show up in the Daisy Pipeline UI unless extra care is taken when updating these. In Dotify Studio, most changes appear by simply updating or adding the jar-file in question.

Neither of the Daisy Pipeline versions offer up-to-date versions of the Dotify
components because updating them is a difficult and time-consuming process with significant 
risk for regression.
