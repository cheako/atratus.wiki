<body class=" hasGoogleVoiceExt">


<!-- BEGIN WAYBACK TOOLBAR INSERT -->
<script type="text/javascript" src="/static/js/disclaim-element.js"></script>
<script type="text/javascript" src="/static/js/graph-calc.js"></script>
<script type="text/javascript" src="/static/jflot/jquery.min.js"></script>
<script type="text/javascript">//<![CDATA[
var __wm = (function(){
var wbPrefix = "/web/";
var wbCurrentUrl = "http://atratus.org/";

var firstYear = 1996;
var imgWidth = 500,imgHeight = 27;
var yearImgWidth = 25,monthImgWidth = 2;
var displayDay = "16";
var displayMonth = "Dec";
var displayYear = "2014";
var prettyMonths = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
var $D=document,$=function(n){return document.getElementById(n)};
var trackerVal,curYear = -1,curMonth = -1;
var yearTracker,monthTracker;
function showTrackers(val) {
  if (val===trackerVal) return;
  var $ipp=$("wm-ipp");
  var $y=$("displayYearEl"),$m=$("displayMonthEl"),$d=$("displayDayEl");
  if (val) {
    $ipp.className="hi";
  } else {
    $ipp.className="";
    $y.innerHTML=displayYear;$m.innerHTML=displayMonth;$d.innerHTML=displayDay;
  }
  yearTracker.style.display=val?"inline":"none";
  monthTracker.style.display=val?"inline":"none";
  trackerVal = val;
}
function getElementX2(obj) {
  var $e=jQuery(obj);
  return (typeof $e=="undefined"||typeof $e.offset=="undefined")?
    getElementX(obj):Math.round($e.offset().left);
}
function trackMouseMove(event,element) {
  var eventX = getEventX(event);
  var elementX = getElementX2(element);
  var xOff = Math.min(Math.max(0, eventX - elementX),imgWidth);
  var monthOff = xOff % yearImgWidth;

  var year = Math.floor(xOff / yearImgWidth);
  var monthOfYear = Math.min(11,Math.floor(monthOff / monthImgWidth));
  // 1 extra border pixel at the left edge of the year:
  var month = (year * 12) + monthOfYear;
  var day = monthOff % 2==1?15:1;
  var dateString = zeroPad(year + firstYear) + zeroPad(monthOfYear+1,2) +
    zeroPad(day,2) + "000000";

  $("displayYearEl").innerHTML=year+firstYear;
  $("displayMonthEl").innerHTML=prettyMonths[monthOfYear];
  // looks too jarring when it changes..
  //$("displayDayEl").innerHTML=zeroPad(day,2);
  var url = wbPrefix + dateString + '/' +  wbCurrentUrl;
  $("wm-graph-anchor").href=url;

  if(curYear != year) {
    var yrOff = year * yearImgWidth;
    yearTracker.style.left = yrOff + "px";
    curYear = year;
  }
  if(curMonth != month) {
    var mtOff = year + (month * monthImgWidth) + 1;
    monthTracker.style.left = mtOff + "px";
    curMonth = month;
  }
}
function hideToolbar() {
  $("wm-ipp").style.display="none";
}
function bootstrap() {
  var $spk=$("wm-ipp-sparkline");
  yearTracker=$D.createElement('div');
  yearTracker.className='yt';
  with(yearTracker.style){
    display='none';width=yearImgWidth+"px";height=imgHeight+"px";
  }
  monthTracker=$D.createElement('div');
  monthTracker.className='mt';
  with(monthTracker.style){
    display='none';width=monthImgWidth+"px";height=imgHeight+"px";
  }
  $spk.appendChild(yearTracker);
  $spk.appendChild(monthTracker);

  var $ipp=$("wm-ipp");
  $ipp&&disclaimElement($ipp);
}
return{st:showTrackers,mv:trackMouseMove,h:hideToolbar,bt:bootstrap};
})();//]]>
</script>
<style type="text/css">
body {
  margin-top:0 !important;
  padding-top:0 !important;
  min-width:800px !important;
}
</style>

<script type="text/javascript">__wm.bt();</script>
<!-- END WAYBACK TOOLBAR INSERT -->

<h1>Atratus Project</h1>
<p>Atratus is a Windows program that can run <i>unmodified</i> Linux binaries,
   eliminating the need to port Linux software to Windows.</p>
<h2>What is it?</h2>

<p>Atratus is Windows software, that provides similar functionality to
<a href="/web/20141216195738/http://www.cygwin.com/">Cygwin</a> using Linux binaries.
Atratus can load ELF format executables created with
gcc under Linux and run them on a Windows system without a CPU emulator or
virtual machine.  Atratus emulates the Linux system call interface, and
works in a similar way to
<a href="/web/20141216195738/http://en.wikipedia.org/wiki/User-mode_Linux">User Mode Linux</a>.</p>

<h2>Who is it useful to?</h2>

<p>Atratus maybe be useful to you if:</p>
<ul>
<li>you have software written for Linux and you want to
   run it on Windows. Atratus can help you to avoid wasting
   time on a Windows port, and concentrate on adding features
   to your Linux software. </li>
<li>you need to use Windows in your workplace, and want
   to work with a Unix-like environment. Atratus is an
   alternative to Cygwin.</li>
</ul>

<h2>What works?</h2>
<p>Applications that work reasonably in v0.12 include:</p>
<ul>
<li>Most <a href="/web/20141216195738/http://www.busybox.net/">busybox</a> utilities (vi, ash, etc)</li>
<li><a href="/web/20141216195738/http://www.victornils.net/tetris/">vitetris</a></li>
<li><a href="/web/20141216195738/http://gondor.apana.org.au/~herbert/dash/">dash</a></li>
<li><a href="/web/20141216195738/http://robotfindskitten.org/download/POSIX/">robotfindskitten</a></li>
<li><a href="/web/20141216195738/http://www.catb.org/esr/greed/">Greed</a></li>
<li>The <a href="/web/20141216195738/https://matt.ucc.asn.au/dropbear/dropbear.html">dropbear</a> ssh client (dbclient).</li>
</ul>

<p>To try it out, download the
   <a href="atratus-v0.12-install.exe">Atratus v0.12 Windows installer</a>,
   extract to your desktop and run one of the batch files (e.g. vitetris.bat)
   under the <b>atratus-v0.12</b> folder.  64-bit Windows is now supported.</p>

<img src="http://s17.postimg.org/ufg4c5qgv/vitetris_20121229_cropped.png" alt="vitetris running in windows cmd shell" title="Vitetris running in atratus" width="480" height="500">

<img src="http://s17.postimg.org/5ngi4x9a7/ash_20130516_cropped.png" alt="ash running in windows cmd shell" title="Ash running in atratus" width="480" height="500">

<!--
    <img src="robotfindskitten-20121227-1.png"
         alt="robotfindskitten in windows cmd shell"
         title="robotfindskitten running in atratus"
         width="480" height="500"/>
-->

<h2>Where's the code?</h2>

<p>Releases are made monthly around the middle of the month, and are announced on the
   <a href="/web/20141216195738/http://atratus.org/mailman/listinfo/atratus-devel">mailing list</a> and
   <a href="/web/20141216195738/https://freecode.com/projects/atratus">Freecode</a>.</p>

<table class="version">
 <tbody><tr> <th>Date</th>
      <th>Version</th>
      <th>Source</th>
      <th>Windows Binary</th>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-August/000012.html">22 Aug 2013</a></td>
      <td>0.12</td>
      <td><a href="atratus-0.12.tar.gz">atratus-0.12.tar.gz</a></td>
      <td><a href="atratus-v0.12-install.exe">atratus-v0.12-install.exe</a></td>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-July/000009.html">19 July 2013</a></td>
      <td>0.11</td>
      <td><a href="atratus-0.11.tar.gz">atratus-0.11.tar.gz</a></td>
      <td><a href="atratus-v0.11-install.exe">atratus-v0.11-install.exe</a></td>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-June/000008.html">16 Jun 2013</a></td>
      <td>0.10</td>
      <td><a href="atratus-0.10.tar.gz">atratus-0.10.tar.gz</a></td>
      <td><a href="atratus-v0.10-install.exe">atratus-v0.10-install.exe</a></td>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-May/000007.html">16 May 2013</a></td>
      <td>0.9</td>
      <td><a href="atratus-0.9.tar.gz">atratus-0.9.tar.gz</a></td>
      <td><a href="atratus-v0.9-install.exe">atratus-v0.9-install.exe</a></td>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-April/000006.html">18 Apr 2013</a></td>
      <td>0.8</td>
      <td><a href="atratus-0.8.tar.gz">atratus-0.8.tar.gz</a></td>
      <td><a href="atratus-v0.8-install.exe">atratus-v0.8-install.exe</a></td>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-March/000003.html">14 Mar 2013</a></td>
      <td>0.7</td>
      <td><a href="atratus-0.7.tar.gz">atratus-0.7.tar.gz</a></td>
      <td><a href="atratus-0.7-bin.zip">atratus-0.7-bin.zip</a></td>
</tr>
 <tr> <td><a href="/web/20141216195738/http://atratus.org/pipermail/atratus-devel/2013-February/000001.html">12 Feb 2013</a></td>
      <td>0.6</td>
      <td><a href="atratus-0.6.tar.gz">atratus-0.6.tar.gz</a></td>
      <td><a href="atratus-0.6-bin.zip">atratus-0.6-bin.zip</a></td>
</tr>
 <tr> <td>18 Jan 2013</td>
      <td>0.5</td>
      <td><a href="atratus-0.5.tar.gz">atratus-0.5.tar.gz</a></td>
</tr>
 <tr> <td>14 Dec 2012</td>
      <td>0.4</td>
      <td><a href="atratus-0.4.tar.gz">atratus-0.4.tar.gz</a></td>
</tr>
 <tr> <td>18 Nov 2012</td>
      <td>0.3</td>
      <td><a href="atratus-0.3.tar.gz">atratus-0.3.tar.gz</a></td>
</tr>
 <tr> <td>16 Oct 2012</td>
      <td>0.2</td>
      <td><a href="atratus-0.2.tar.gz">atratus-0.2.tar.gz</a></td>
</tr>
 <tr> <td>15 Aug 2012</td>
      <td>0.1</td>
      <td><a href="atratus-0.1.tar.gz">atratus-0.1.tar.gz</a></td>
</tr>
</tbody></table>

<p>Source code is also available via git at <a href="git://atratus.org/git/atratus">git://atratus.org/git/atratus</a>
   and browsable via <a href="/web/20141216195738/http://atratus.org/git">gitweb</a>.</p>

<p>Source code for the binary package (busybox, vitetris and robotfindskitten)
   is available <a href="/web/20141216195738/http://atratus.org/source">here</a>.  The build script is available
   as a separate
   <a href="/web/20141216195738/http://atratus.org/git/?p=atratus-dist.git;a=summary">git</a>
   repository.</p>

<p>Atratus source code is licenced under the <a href="/web/20141216195738/http://www.gnu.org/licenses/lgpl-2.1.html">LGPL v2</a></p>

<p>If you don't wish to compile atratus yourself, use the self-extracting installer.</p>

<h2>Features</h2>

<ul>
<li> Correct fork() and exec(), which have been a stubling block of previous
     Linux-binary-on-Windows work.</li>

<li> Supports interprocess pipes.</li>

<li> VT100 terminal emulation in the Windows console.</li>

<li> Supports both dynamically and staticly linked executables.</li>

<li> Supports <a href="/web/20141216195738/http://www.gnu.org/software/libc/">glibc</a> 2.15</li>

<li> "userspace" is isolated in a separate address space, and cannot corrupt "kernel" state.</li>

<li> The filesystem supports Cygwin style symbolic links on top of NTFS</li>

<li> TCP and UDP sockets</li>

<li> Compatibility: <br>
     <table>
      <tbody><tr><th>OS Version     </th><th>32-bit         </th><th>64-bit         </th>  </tr>
      <tr><td>Windows 2000   </td><td class="no">  no</td><td>n/a            </td>  </tr>
      <tr><td>Windows XP     </td><td class="yes">yes</td><td class="yes">?  </td>  </tr>
      <tr><td>Windows Vista  </td><td class="yes">?  </td><td class="yes">?  </td>  </tr>
      <tr><td>Windows 7      </td><td class="yes">yes</td><td class="yes">yes</td>  </tr>
      <tr><td>Windows 8      </td><td>            ?  </td><td>            ?  </td>  </tr>
     </tbody></table>
     <p>Vista and Windows 8 may work, but are untested.</p>
    </li>

</ul>

<h2>Hasn't this been done before? What's different?</h2>

<p>There are a number of projects that run Posix source or Linux binaries
on Windows with various features and limitations:</p>

<ul>
 <li><a href="/web/20141216195738/http://lbw.sourceforge.net/">lbw</a> depends on Microsoft's
       <a href="/web/20141216195738/http://en.wikipedia.org/wiki/Interix">Interix</a>.</li>

 <li><a href="/web/20141216195738/http://www.ugcs.caltech.edu/~steven/lxrun/">lxrun</a> for SCO</li>

 <li><a href="/web/20141216195738/http://www.cygwin.com/">Cygwin</a>, provides POSIX
     source code compatibility only.</li>

 <li><a href="/web/20141216195738/http://sourceforge.net/projects/line">LINE</a>
     is no longer actively developed</li>

 <li><a href="/web/20141216195738/http://umlwin32.sourceforge.net/">UMLWIN32</a>
     was a usermode port of the Linux kernel.</li>

 <li><a href="/web/20141216195738/http://sourceforge.net/projects/keow/">KEOW</a>
      Kernel emulator on Windows, appears to be no longer developed</li>

 <li><a href="/web/20141216195738/http://www.colinux.org/">Cooperative Linux</a>
     is Linux running a driver/service in the Windows kernel.
     Requires Admin privilege to install.</li>

 <li><a href="/web/20141216195738/http://www.andlinux.org/">andLinux</a> is Ubuntu + colinux</li>

</ul>

<h2>What's the name mean?</h2>
<p><i>atratus</i> is the 
   <a href="/web/20141216195738/http://www.latin-dictionary.net/search/latin/atratus">Latin word for darkened or black</a>.</p>
<p><i>cygnus atratus</i> is the scientific name for the
   <a href="/web/20141216195738/http://en.wikipedia.org/wiki/Black_Swan">Black Swan</a>,
   an Australian bird.  
   <a href="/web/20141216195738/http://en.wikipedia.org/wiki/The_Black_Swan_(Taleb_book)">The Black Swan</a>
   is a book written by
   <a href="/web/20141216195738/http://en.wikipedia.org/wiki/Nassim_Nicholas_Taleb">Nassim Taleb</a>
   about improbably events.</p>
<img src="http://s2.postimg.org/jhj8t8hm1/cygnus_atratus.png" alt="Photo of a black swan" title="Cygnus Atratus, the black swan" width="271" height="132">

<h2>Mailing list</h2>

<p><a href="/web/20141216195738/http://atratus.org/mailman/listinfo/atratus-devel">atratus-devel</a> - patches, feedback and other discussion about the atratus project</p>

<p>For issues with the website/mailing list, please <a href="mailto:mike@atratus.org" onclick="window.open('https://mail.google.com/mail/?view=cm&amp;tf=1&amp;to=mike@atratus.org&amp;cc=&amp;bcc=&amp;su=&amp;body=','_blank');return false;">mail me</a> directly.</p>








<!--
     FILE ARCHIVED ON 19:57:38 Dec 16, 2014 AND RETRIEVED FROM THE
     INTERNET ARCHIVE ON 18:35:52 May 18, 2015.
     JAVASCRIPT APPENDED BY WAYBACK MACHINE, COPYRIGHT INTERNET ARCHIVE.

     ALL OTHER CONTENT MAY ALSO BE PROTECTED BY COPYRIGHT (17 U.S.C.
     SECTION 108(a)(3)).
-->
</body>