**Infrastructure Inventory:**
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/AlluAsho/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/AlluAsho/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;}
.xl66
	{color:#24292F;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl67
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Tropos | https://portal.tropos-rnd.com/projects/stratus/services/returns
-- | --
Git Repository (Terraform/Terragrunt) | https://github.azc.ext.hp.com/stratus/stratus-returns-devops
Pipeline (dev) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15010
Pipeline (pie) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15878
Pipeline (stg) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=19103
Database (dev) | stratus-returns-dev
Database (pie) | stratus-returns-pie
Database (stg) | stratus-returns-stg
Database Credentials |  
ApiGee Proxy | https://hp.apigee.com/platform/hpcorp-volga/proxies/FulfillmentAPIs/overview/19
ApiGee Repository | https://github.azc.ext.hp.com/stratus/stratus-apigee/tree/master/api-proxies/ReturnsAPIs
ApiGee Pipeline | https://dev.azure.com/hpcodeway/Stratus/\_build?definitionId=1235



</body>

</html>


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/AlluAsho/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/AlluAsho/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:#24292F;
	font-size:10.0pt;
	font-family:"Segoe UI", sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
.xl66
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:white;
	mso-pattern:black none;
	white-space:normal;
	padding-left:12px;
	mso-char-indent-count:1;}
-->

</head>

<body link="#0563C1" vlink="#954F72">



Git   Repository | https://github.azc.ext.hp.com/stratus/returns
-- | --
Git E2E Repository | https://github.azc.ext.hp.com/stratus/returns-promotion-e2e
Pipeline (dev) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=16336
Pipeline (pie) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15011
Pipeline Promotion (stg) | https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15882
Health Endpoint (dev) | https://stratus-dev.tropos-rnd.com/returns/actuator/ping
Health Endpoint (pie) | https://stratus-pie.tropos-rnd.com/returns/actuator/ping
Health Endpoint (stg) | https://stratus-stg.tropos-rnd.com/returns/actuator/ping
ApiGee Endpoint (dev) |  
ApiGee Endpoint (pie) |  
ApiGee Endpoint (stg) |  



</body>

</html>

Tropos	https://portal.tropos-rnd.com/projects/stratus/services/returns
Git Repository (Terraform/Terragrunt)	https://github.azc.ext.hp.com/stratus/stratus-returns-devops
Pipeline (dev)	https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15010
Pipeline (pie)	https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=15878
Pipeline (stg)	https://dev.azure.com/hpcodeway/Stratus/_build?definitionId=19103
Database (dev)	stratus-returns-dev
Database (pie)	stratus-returns-pie
Database (stg)	stratus-returns-stg
Database Credentials	
ApiGee Proxy	https://hp.apigee.com/platform/hpcorp-volga/proxies/FulfillmentAPIs/overview/19
ApiGee Repository	https://github.azc.ext.hp.com/stratus/stratus-apigee/tree/master/api-proxies/ReturnsAPIs
ApiGee Pipeline	[https://dev.azure.com/hpcodeway/Stratus/\_build?definitionId=1235](https://dev.azure.com/hpcodeway/Stratus/%5C_build?definitionId=1235)