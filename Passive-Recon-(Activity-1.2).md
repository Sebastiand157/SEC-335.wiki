

## 1. Target: 
Company - union mutual insurance company (Located in Montpelier, VT)
https://www.unionmutual.com/

## 2. Make a list of all websites identified in your recon so far.  Use Netcraft.com to generate site reports for those sites

NS89.WORLDNIC.com
whois.networksolutions.com
http://e6.o.lencr.org/

### 3. Script :)

#! /bin/bash
input = “/home...<Your full location to this file>.../metagoo_out/mydomainfiles.txt”
counter=0
while read -r line
do
curl “${line}” -o “/home...<Your full location to this folder>.../${counter}.pdf”
let counter++
done < “${input}”

Using this script above we are able to get a list of websites to complete part 3.

## 4. Explore Google Hacking
Searches:
intext:unionmutual filetype:pdf
This returned a lot of PDFs on the financial state of the company. 
It also returned articles by a company named GuideWire. This seems to be the vendor they use
to develop and maintain the platform insuranceNow. This would be a good web app to target
in a pentest.

"intext:unionmutual tech"
https://www.unionmutual.com/news/union-mutual-adopts-cloud-technology-via-iscs/
This article shows that UM uses AWS for their cloud infrastructure and data storage. AWS could
be a good target for potential pentesting.

## 5. Compile notes for further research
Public Domains
https://www.unionmutual.com/wp-content/uploads/2018/03/UM2017AnnReport_LowResWeb.pdf
https://www.unionmutual.com/wp-content/uploads/2016/04/2013UMAnnReportWeb.pdf
https://www.unionmutual.com/wp-content/uploads/2019/03/UM_2018FinanStatement_Web.pdf
https://www.unionmutual.com/wp-content/uploads/2016/04/UM_2010AnnRept_web.pdf
https://www.unionmutual.com/wp-content/uploads/2016/04/2012UMAnnReportWeb.pdf
https://www.unionmutual.com/wp-content/uploads/2019/04/UM_2018FinanStatement_Web2.pdf
https://www.unionmutual.com/wp-content/uploads/2016/04/UM2016AnnReport_web2.pdf
https://www.unionmutual.com/wp-content/uploads/2016/04/UM2011AnnReptweb.pdf
https://www.unionmutual.com/wp-content/uploads/2024/04/UnionMutual_AnnualReport_2023.pdf
https://www.unionmutual.com/wp-content/uploads/2021/08/UM2020FinancialStatement_RevWeb.pdf
https://my.unionmutual.com/
https://my.unionmutual.com/makePaymentAnonymous

Public Systems to Scan
https://my.unionmutual.com
https://www.unionmutual.com/

