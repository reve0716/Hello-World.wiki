<div align="left"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/ekdi.png"></div>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/coc.png"></div> 
<div align="right"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/coclogo.jpg"></div>

<h1 align="center"><b>Open Grid 1.0</b></h1>
<h2 align="center"><b>Test Cases</b></h2>
<h4 align="center"><b>Version 1.0</b></h4><br>
<p align="center"><b>Submitted By</b></p> 
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/ekdi.png"> </div>
<h5 align="center"><b>May 2015</b></h5>


# Table of Contents

* [ACCEPTANCE](#acceptance)
* [REVISION HISTORY](#revision-history)
* [PROJECT OVERVIEW](#project-overview)
    * [Document Purpose](#document-purpose)
* [SETUP](#setup)
    * [Test Environment and Client](#test-environment-and-client)
* [OPEN GRID 1.0 (OG1.0) APPLICATION TEST CASES](#open-grid-1.0-(o.g1.0)application-test-cases)
    * [User Roles](#user-roles)
    * [Authentication and Authorization](#authentication-and-authorization)
* [FUNCTIONAL REQUIREMENTS] (#functional-requirements)
    * [Login and Logout] (#login-and-logout)
    * [Session Time-Out] (#session-time-out)
    * [Page Layout](#page-layout)
    * [Quick Search](#quick-search)
    * [Monitor Mode of Quick Search](#monitor-mode-of-quick-search)
    * [Advanced Search](#advanced-search)
    * [Table Functions](#table-functions)
    * [Managed Saved Queries](#managed-saved-queries)
* [ADMINISTRATION "MANAGE" FUNCTION](#administration-manage-function)
    * [User Administration](#user-administration)
    * [Group Administration](#group-administration)
 

The quick search help feature assist users in performing a valid quick search. Each search is unique based on query type; you can perform a quick search by typing in the keyword followed by the key phrase (the descriptive text). Below are the different search formats for properly executing a search.
<br> </p>
######Quick Search Syntax: &lt;keyword&gt;  &lt;key phrase&gt;

<br>
<table>
       <thead>   
   <tr>
        <th>Query Type</th>
        <th>Description</th>
        <th>Command Syntax</th>
	<th>Example</th>
    </tr>
    <tr>
 <td width="25%">Address</td> <TD width="30%">Finds the specified address.</TD> <TD width="20%">&lt;number&gt; &lt;direction&gt; &lt;streetname&gt;</TD> <TD width="40%">50 W. Washington</TD>     
    </tr>
	<tr>
        <td>Latitude and Longitude</td>	<TD>Displays a marker to show location of latitude and longitude.</TD> <TD>&lt;latitude&gt;, &lt;longitude&gt;</TD> <TD>41.8270, -87.6423</TD>       
    </tr>	
	<tr>
 <td>Place Name</td> <TD>Shows specified location.</TD> <TD>&lt;name of place&gt;</TD> <TD>Daley Center</TD>
    </tr>
	<tr>
 <td>Tweets</td> <TD>Displays recent tweets matching keyword, if provided. Keywords can be a bareword or a double-quoted set of words.</TD> <TD>tweet &lt;keyword&gt;</TD> <td>tweet<br> tweet coupon<br> tweet "coupon"</td>
</tr>	
<tr>
  <td>Weather</td> <TD>Displays a pointer on the map showing weather information for the zip code specified.</TD> <TD>weather &lt;zip code&gt;</TD> <TD>weather 60601</TD></ul>
    </tr>
</table>

<a href="#top">Back to top</a>


