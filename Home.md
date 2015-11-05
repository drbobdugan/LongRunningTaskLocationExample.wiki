## LongRunningTaskLocationExactionample

A minimized project that demonstrates how create a long running iOS background task using location.

The project can be run from xcode (lots of good debugging feedback) or standalone. After downloading, building, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskLocationExample/Screenshot.png" height=500/>

- `Latitude`: the location latitude in degrees
- `Longitude`: the location longitude in degrees
- `Speed`: the speed of the iOS device in m/s

While application is in background and suspended (e.g. press the home button and swipe to another application) iOS treats the application as a long-running background task with INFINITE time.  Console output from the time observer method verifies this:

<pre>
2015-11-05 12:13:27.191 LongRunningTaskLocationExample[1788:397433] -[AppDelegate application:didFinishLaunchingWithOptions:]
2015-11-05 12:13:27.273 LongRunningTaskLocationExample[1788:397433] -[AppDelegate applicationDidBecomeActive:]
2015-11-05 12:13:27.282 LongRunningTaskLocationExample[1788:397433] <+42.34144212,-71.36094516> +/- 10.00m (speed 0.43 mps / course 58.01) @ 11/5/15, 12:12:07 PM Eastern Standard Time
2015-11-05 12:13:27.412 LongRunningTaskLocationExample[1788:397433] <+42.34144239,-71.36094487> +/- 65.00m (speed -1.00 mps / course -1.00) @ 11/5/15, 12:13:27 PM Eastern Standard Time
2015-11-05 12:13:27.439 LongRunningTaskLocationExample[1788:397433] <+42.34144281,-71.36094747> +/- 65.00m (speed -1.00 mps / course -1.00) @ 11/5/15, 12:13:27 PM Eastern Standard Time
2015-11-05 12:13:27.673 LongRunningTaskLocationExample[1788:397433] <+42.34143659,-71.36095707> +/- 65.00m (speed -1.00 mps / course -1.00) @ 11/5/15, 12:13:27 PM Eastern Standard Time
2015-11-05 12:13:29.416 LongRunningTaskLocationExample[1788:397433] <+42.34142014,-71.36113749> +/- 65.00m (speed -1.00 mps / course -1.00) @ 11/5/15, 12:13:29 PM Eastern Standard Time
2015-11-05 12:13:33.215 LongRunningTaskLocationExample[1788:397433] <+42.34136236,-71.36114616> +/- 50.00m (speed 0.00 mps / course -1.00) @ 11/5/15, 12:13:33 PM Eastern Standard Time
2015-11-05 12:13:34.224 LongRunningTaskLocationExample[1788:397433] <+42.34136236,-71.36114616> +/- 30.00m (speed 0.00 mps / course -1.00) @ 11/5/15, 12:13:34 PM Eastern Standard Time
2015-11-05 12:13:34.748 LongRunningTaskLocationExample[1788:397433] -[AppDelegate applicationWillResignActive:]
2015-11-05 12:13:35.214 LongRunningTaskLocationExample[1788:397433] <+42.34136236,-71.36114616> +/- 30.00m (speed 0.00 mps / course -1.00) @ 11/5/15, 12:13:35 PM Eastern Standard Time
2015-11-05 12:13:35.216 LongRunningTaskLocationExample[1788:397433] State: Inactive, BackgroundTimeRemaining: Infinite
2015-11-05 12:13:35.369 LongRunningTaskLocationExample[1788:397433] -[AppDelegate applicationDidEnterBackground:]
2015-11-05 12:13:36.215 LongRunningTaskLocationExample[1788:397433] <+42.34136236,-71.36114616> +/- 30.00m (speed 0.00 mps / course -1.00) @ 11/5/15, 12:13:36 PM Eastern Standard Time
2015-11-05 12:13:36.216 LongRunningTaskLocationExample[1788:397433] State: Background, BackgroundTimeRemaining: Infinite
2015-11-05 12:13:37.213 LongRunningTaskLocationExample[1788:397433] <+42.34136236,-71.36114616> +/- 30.00m (speed 0.00 mps / course -1.00) @ 11/5/15, 12:13:37 PM Eastern Standard Time
2015-11-05 12:13:37.216 LongRunningTaskLocationExample[1788:397433] State: Background, BackgroundTimeRemaining: Infinite
2015-11-05 12:13:38.204 LongRunningTaskLocationExample[1788:397433] <+42.34136236,-71.36114616> +/- 30.00m (speed 0.00 mps / course -1.00) @ 11/5/15, 12:13:38 PM Eastern Standard Time
2015-11-05 12:13:38.206 LongRunningTaskLocationExample[1788:397433] State: Background, BackgroundTimeRemaining: Infinite
...
2015-11-05 12:13:46.299 LongRunningTaskLocationExample[1788:397433] -[AppDelegate applicationDidBecomeActive:]
2015-11-05 12:13:47.184 LongRunningTaskLocationExample[1788:397433] <+42.34165158,-71.36105907> +/- 30.00m (speed 0.29 mps / course 56.60) @ 11/5/15, 12:13:47 PM Eastern Standard Time
2015-11-05 12:13:48.277 LongRunningTaskLocationExample[1788:397433] <+42.34165812,-71.36097710> +/- 30.00m (speed 0.26 mps / course 152.58) @ 11/5/15, 12:13:48 PM Eastern Standard Time
...
</pre>