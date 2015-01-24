This is a description and walkthrough for the +acmenews XDI2 demo.

## Scenario

A business requesting authority (RA) requests a cloud number for login purposes from an individual authorizing authority (AA). This happens via a button on a webpage.

	RA: +acmenews / [+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5
	AA: =markus / [=]!:uuid:91f28153-f600-ae24-91f2-8153f600ae24

## Sequence Diagram

[![](http://projectdanube.github.io/xdi2-connect-acmenews/websequencediagrams.png)](http://projectdanube.github.io/xdi2-connect-acmenews/websequencediagrams.png)

## Walkthrough

**Step 1:** The user (AA) views the RA's website in their browser.

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_1.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_1.png)

The website contains an "XDI Connect" button, which contains an XDI connection request. The purpose of the XDI connection request is to ask the AA to establish a new XDI link contract in their personal cloud.

The user clicks the "XDI Connect" button.

The XDI connection request:

	([+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@1$do/$get)/$is$ref/{}
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@0/$do/({$to}/[+]!:uuid:ca51aeb9-e09e-4305-89d7-87a944a1e1fa)[+]!:uuid:ca51aeb9-e09e-4305-89d7-87a944a1e1fa#community$do
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@0/$is()/({$to})
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@0$do/$do{}/[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5#login{$do}
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@0<$sig>/$is#/$sha$256$rsa$2048
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@1/$do/({$to}/[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5)[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5#login$do
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@1/$is()/({$to})
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@1<$sig>/$is#/$sha$256$rsa$2048
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@0<#return><$uri>&/&/"https://acmenews.projectdanube.org/acmenews-return"
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@0<$sig>&/&/"....."
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@1<#return><$uri>&/&/"https://acmenews.projectdanube.org/acmenews-return"
	[+]!:uuid:0b0a38c7-1120-4194-ad4c-2f52acc0e1a5[$msg]@1<$sig>&/&/"....."

**Step 2:** After clicking the "XDI Connect" button, the user arrives at the XDI Connect Service.

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_2.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_2.png)

The sole purpose of this service is to find the user's XDI Auth Service and XDI Cloud. This is necessary because XDI cloud names and cloud numbers are abstract identifiers that rely on a Discovery Service. Possible alternatives to the XDI Connect Service may be: 1. Using an XDI-aware browser plugin to intercept the "XDI Connect" button, or 2. Using client-side JavaScript to fulfill the same purpose as the XDI Connect Service.

The user types their cloud name. A cookie can be set to omit this step in subsequent flows.

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_3.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_3.png)

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_4.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_4.png)

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_5.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_5.png)

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_6.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_6.png)

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_7.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_7.png)

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_8.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_8.png)

[![](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_9.png)](http://projectdanube.github.io/xdi2-connect-acmenews/shot_acmenews_9.png)
