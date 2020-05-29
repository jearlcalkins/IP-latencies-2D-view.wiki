Welcome to the IP-latencies-2D-view wiki!

This heatmap is a 2D view of ping latency times for the 188.114.96.0/20 network.  Using the ping command to acquire 4096 is time consuming and not practical.  For a much faster way to; ping a large internet subnet, please see this repository: [Concurrent Ping](https://github.com/jearlcalkins/con-ping).  

A file of 4096 ping results, starting out with 188.114.96.0 thru 188.114.111.255, is mapped into 2 dimensions via a fractal Hilbert Curve transformation, onto a png image file.  The hilbert curve transforms sequential IP addresses, into a cartesian XY coordinate system, keeping adjacent IP addresses, close to each other in the 2D space.

![single PNG file - one ping snapshot of the /20 ](https://github.com/jearlcalkins/IP-latencies-2D-view/blob/master/188.114.96.0-20-1590469441.png)


![GIF animation of, 82 hourly ping stat snapshots](https://github.com/jearlcalkins/IP-latencies-2D-view/blob/master/188.114.96.0-20.gif)



