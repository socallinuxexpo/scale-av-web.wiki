<h2>A/V Monitoring Workstation installation</h2>
<ul>
<li>OS version</li>
<li>Video driver</li>
<li>VLC settings</li>
</ul>

<h2>Starting the AV monitoring workstation, services and applications</h2>
<ul>
<li>Turn on the workstation</li>
<li>Log in as user 'monitor'</li>
<li>Make sure you have networking</li>
<li>Start Jackd
<pre>
  /home/all/jackd &
</pre></li>
<li>Start the monitoring suite of VLC instances
<pre>
  /home/all/monitor_all
</pre></li>
<li>We are using the i3 desktop.  Some useful keyboard shortcuts are:</li>

<table><tr><th>Key</th><th>Function</th></tr>
<tr><td>Windows-Arrow</td><td>Switch focus to next window</td></tr>
<tr><td>Windows-Shift-Arrow</td><td>Move the currently focused window</td></tr>
<tr><td>Windows H</td><td>Tile the currently focused window horizonally</td></tr>
<tr><td>Windows-Shift-Number</td><td>Move the currently focused window to monitor 'Number'</td></tr>
<tr><td>Windows-D</td><td>Open the menu</td></tr>
<tr><td>Windows-V</td><td>Tile the currently focused window vertically</td></tr>
<tr><td>Alt Enter</td><td>Open a shell</td></tr>
</table>
</ul>

</h3>Troubleshooting the AV monitoring workstation</h3>
<ul>
<li>If a VLC instance hangs
<pre>
pkill -f <room_name>
</pre></li>
</ul>

<h2>The camera control web page</h2>
* Connect to the <a href="http://centuryab.scaleav.us/html-frontend/operate.html">camera control page</a>
* Choose a room from the yellow menu bar at the top of the screen
* The slides display in the lower right, the video stream in the upper left of the screen
<h3>Controls</h3>
<ul>
<li><b>Camera controls</b>
  <ul>
  <li>Pan moves the camera left and right</li>
  <li>Tilt moves the camera up and down.  Zero is looking straight out.</li>
  <li>Zoom controls are not currently stable.  After making a change either numerically or by using the handles you need to click on another control to execute the change.</li>
  <li>Step affects the amount the handles (up and down arrows) change the value for the other three controls</li>
  </ul></li>
<li><b>Signs</b> allows the conference slide show to be rebooted</li>
<li><b>Overflow Streaming</b> allows splitting the stream to a second room</li>
<li><b>Recording</b> allows control of the recorded stream
  <ul>
  <li>If the center section of the slider disappears refresh the page</li>
  </ul></li>
<li><b>KVM</b>
  <ul>
  <li>Side A of the KVM displays the show banner stream</li>
  <li>Side B of the KVM is for the presenter's slides</li>
  </ul></li>
<li>The <b>Scan</b> Converter controls affect the slides</li>
</ul>