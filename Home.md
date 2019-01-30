<div align="center">

<center>

<table border="0" cellpadding="0" cellspacing="0" style="border-collapse: collapse" bordercolor="#111111" id="AutoNumber1" width="741" height="2486">

<tbody>

<tr>

<td width="66" height="30" bgcolor="#99CCFF">

**<font face="Arial">![](images/dotnet-csharp-icon.gif)</font>**

</td>

<td width="617" height="30" bgcolor="#99CCFF" colspan="5">

**<font face="Arial">TZ4Net Library</font>**

</td>

</tr>

<tr>

<td width="11" height="232" bgcolor="#C0C0C0" align="left" rowspan="2"></td>

<td width="1074" height="189" bgcolor="#C0C0C0" align="left" colspan="4"> 

<font face="Arial" size="2">C# /.NET implementation of timezone class based on Olson database (often called tz or zoneinfo). As opposite to Win32/.NET API, it allows to perform conversion of arbitrary time between arbitrary time zones.</font>

<font face="Arial" size="2">  
**Key features:**</font>

*   <font face="Arial" size="2">OlsonTimeZone class which subclasses System.TimeZone</font>
*   <font face="Arial" size="2">Leapsecond support</font>
*   <font face="Arial" size="2">Time validation against "spring forward" and "fall back" regions</font>
*   <font face="Arial" size="2"><span id="SampleInfoControl_LabelDescription">Unicode CLDR v.27.0.1 based mapping between Win32 Id and Olson name</span></font>
*   <font face="Arial" size="2">Multiple naming scheme: TZIDs, aliases, abbreviations, Win32 ids and names, military letters and names</font>
*   <font face="Arial" size="2">Latest version of tz package - 2018d</font>
*   <font face="Arial" size="2">Zone explorer in demo application to allow browsing timezone data</font>
*   <font face="Arial" size="2">100% managed code</font>
*   <font face="Arial" size="2">ASP.NET hosting, No-touch and Click-once deployment friendly: no access to file system or registry needed, allows partially trusted callers</font>
*   <font face="Arial" size="2">Freeware</font>

</td>

<td width="79" height="2001" bgcolor="#C0C0C0" align="left" rowspan="12"> </td>

</tr>

<tr>

<td width="1074" height="43" bgcolor="#C0C0C0" align="left" colspan="4" bordercolor="#008000"><font face="Arial" size="2">**Thread safety**: Library is not thread safe by design.  None of static and instance members are guaranteed to be thread safe. In multithreaded environments like ASP.NET, an access to library class members must by synchronized by the client code.</font></td>

</tr>

<tr>

<td width="11" height="48" bgcolor="#C0C0C0" rowspan="3"> </td>

<td width="57" height="48" bgcolor="#C0C0C0" rowspan="3">

<font face="Arial">![](images/icon-zip.gif)</font>

</td>

<td width="678" height="16" bgcolor="#C0C0C0">**<font size="2" face="Arial">[Download](download.htm)</font>**</td>

<td width="154" height="48" bgcolor="#C0C0C0" rowspan="3">![](images/supports20.JPG)</td>

</tr>

<tr>

<td width="603" height="16" bgcolor="#C0C0C0"><font color="#666666" size="2" face="Arial">version 3.9.7 April 24, 2018</font></td>

</tr>

<tr>

<td width="603" height="16" bgcolor="#C0C0C0"><font face="Arial" size="2" color="#666666">tz4netv3-2018d.zip (size: 6.59 MB)</font></td>

</tr>

<tr>

<td width="11" height="1721" bgcolor="#C0C0C0" rowspan="7"> </td>

<td width="986" height="70" bgcolor="#C0C0C0" colspan="4" align="center">

<font face="Arial" size="2" color="#FF0000">**Important note for VS 2008 users :** </font><font face="Arial" size="2">Project migrated to VS 2008 fails on accessing both embedded resource files. Workaround is to add additional .resources suffix to their names so they are named **_zoneinfo.resources.resources_** and **_cldrinfo.resources.resources_** accordingly.</font>

</td>

</tr>

<tr>

<td width="986" height="34" bgcolor="#C0C0C0" colspan="4" align="center">**<font face="Arial" size="2">Architecture diagram :</font>**</td>

</tr>

<tr>

<td width="986" height="474" bgcolor="#C0C0C0" colspan="4" align="center" style="padding: 0">![](images/TZ4Net.jpg)</td>

</tr>

<tr>

<td width="986" height="58" bgcolor="#C0C0C0" colspan="4" align="center">**<font face="Arial" size="2">Sample code that does not use leap seconds:</font>**</td>

</tr>

<tr>

<td width="986" height="551" bgcolor="#FFFFFF" colspan="4" align="center" style="border-style: solid; border-width: 1; padding-left: 4; padding-right: 4; padding-top: 1; padding-bottom: 1">

<font face="Courier New" size="2"><font color="#0000FF">using</font> TZ4Net;  

<font color="#0000FF">static</font> DateTime Convert(DateTime srcTime, <font color="#0000FF">string</font> srcName, <font color="#0000FF">string</font> dstName)  
{  
  <font color="#0000FF">if</font> (OlsonTimeZone.LookupName(srcName) == <font color="#0000FF">null</font>)  
  {  
    <font color="#0000FF">throw new</font> ArgumentException("<font color="#008000">Unknown source timezone name.</font>");  
  }  
  if (OlsonTimeZone.LookupName(dstName) == <font color="#0000FF">null</font>)  
  {  
    <font color="#0000FF">throw new</font> ArgumentException("<font color="#008000">Unknown destintation timezone name.</font>");  
  }  
  OlsonTimeZone srcZone = OlsonTimeZone.GetInstance(srcName);  
  TimeCheckResult srcCheckRes = srcZone.CheckLocalTime(srcTime);  
  <font color="#0000FF">switch</font> (srcCheckRes)  
  {  
    <font color="#0000FF">case</font> TimeCheckResult.Valid :  
    {  
      OlsonTimeZone dstZone = OlsonTimeZone.GetInstance(dstName);  
      DateTime dstTime = dstZone.ToLocalTime(srcZone.ToUniversalTime(srcTime));  
      <font color="#0000FF">return</font> dstTime;  
    }  
    <font color="#0000FF">case</font> TimeCheckResult.InSpringForwardGap :  
    <font color="#0000FF">case</font> TimeCheckResult.InFallBackRange :  
    {  
      <font color="#0000FF">throw new</font> ArgumentException("<font color="#008000">Source time in transition period.</font>");  
    }  
    <font color="#0000FF">default</font> :  
    {  
      <font color="#0000FF">throw new</font> ArgumentException("<font color="#008000">Source time out of range.</font>");  
    }  
  }  
}</font>

</td>

</tr>

<tr>

<td width="986" height="63" bgcolor="#C0C0C0" colspan="4" align="center">**<font face="Arial" size="2">Sample code that uses leap seconds:</font>**</td>

</tr>

<tr>

<td width="986" height="487" bgcolor="#FFFFFF" colspan="4" align="center" style="border-style: solid; border-width: 1; padding-left: 4; padding-right: 4; padding-top: 1; padding-bottom: 1">

<font face="Courier New" size="2"><font color="#0000FF">using</font> TZ4Net;</font>

<font face="Courier New" size="2"><font color="#0000FF">static</font> ZoneInfo.Time Convert(ZoneInfo.Time srcTime, <font color="#0000FF">string</font> srcName, <font color="#0000FF">string</font> dstName)  
{  
<font color="#0000FF">  if</font> (Array.IndexOf(ZoneInfo.GetAllNames("<font color="#008000">zoneinfo-leaps</font>"), srcName) < 0)  
  {  
<font color="#0000FF">    throw new</font> ArgumentException("<font color="#008000">Unknown source timezone name.</font>");  
  }  
  if (Array.IndexOf(ZoneInfo.GetAllNames("<font color="#008000">zoneinfo-leaps</font>"), dstName) < 0)  
  {  
    <font color="#0000FF">throw new</font> ArgumentException("<font color="#008000">Unknown destintation timezone name.</font>");  
  }  
  ZoneInfo srcZone = <font color="#0000FF">new</font> ZoneInfo(srcName, "<font color="#008000">zoneinfo-leaps</font>");  
  ZoneInfo dstZone = <font color="#0000FF">new</font> ZoneInfo(dstName, "<font color="#008000">zoneinfo-leaps</font>");  
  <font color="#0000FF">long</font> srcClock = ZoneInfo.MinClock;  
  <font color="#0000FF">try</font>  
  {  
    srcClock = srcZone.GetClockFromLocal(srcTime);  
  }  
  <font color="#0000FF">catch</font> (ArgumentException)  
  {  
    <font color="#0000FF">throw new</font> ArgumentException("<font color="#008000">Invalid source time.</font>");  
  }  
  <font color="#0000FF">return</font> dstZone.GetLocalTime(srcClock);  
}</font>

</td>

</tr>

<tr>

<td width="610" height="455" bgcolor="#C0C0C0" colspan="6"> </td>

</tr>

</tbody>

</table>

</center>

</div>

<div align="center">

<center>[![wordpress blog stats](http://c.statcounter.com/5598835/0/86aa5486/0/)](http://www.statcounter.com/wordpress.com/ "wordpress blog stats")</center>

</div>
