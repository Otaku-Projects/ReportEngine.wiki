Welcome to the ReportEngine wiki!

Here you will get the quick guide for report engines

## EPPlus
[EPPlus 5 document and quick guide](https://github.com/KeithPoonNS/ReportEngine/wiki/EPPlus-Quick-Guide)

## iText7
[iText7 document and quick guide](https://github.com/KeithPoonNS/ReportEngine/wiki/iText7-Quick-Guide)

## Open XML SDK
[Open XML SDK quick guide](https://github.com/Otaku-Projects/ReportEngine/wiki/Open-XML-SDK-Quick-Guide)

## Puppeteer
[Puppeteer/Puppeteer-Report document and quick guide](https://github.com/KeithPoonNS/ReportEngine/wiki/Puppeteer-Quick-Guide)


# Conclusion
In general speaking, declear you need, excel or pdf or both, read or write or both.

In sample words, it depends and subjective.

However, in shorts, if the costs not a problem, pay for it will save you a lot of times

the generation approach listed below:

For excel

- front end, use javascript to generate xlsx (in xml format), less implement time, hard to do comprehensive layout
- back end, framework/engine providing a design tool to design and save the layout as a template, allowed to feed the data set(s) to template, to 
- back end, having a template excel in back end, read and copy the template then fill your data in the cell by row/column

For pdf

- front end/back end, use javascript to call pdf api, create pdf components with coordinate (width, height, x, y), hard to handle comprehensive layout
- front end, use canvas HTML element to capture the a specific area of screen in browser and print as a pdf
- front end, use javascript to call browser print function to print your page as a pdf
- back end, convert a excel to pdf
- back end, convert html (maybe with limited css) to pdf

## For excel manipulation read/write (xlsx, xls)
After the test, I rank the tool from 1 to bigger number, 1 is the most perferable.
1. EPPlus5, api is straight forward, easy to understand and use, implemented excel like behaviors, most advcanced features (chart, pivot table, header, footer, print number, cell validation..etc), support xlsx
2. Jasper Report, Java based program, officia provide a c# wrapped for call support xlsx, xls
3. OpenXmlSDK, microsoft provides basic API, required to read dehumanized, complex, extremely long documentation
4. Crystal Report, support xlsx, xls, bad excel generation because of the design, for details please read below 4 Urls
> https://archive.sap.com/documents/docs/DOC-39608
> 
> https://userapps.support.sap.com/sap/support/knowledge/en/1198296?fbclid=IwAR0_KR9veTxUJG_LituJlLSBYrvG6BZN3_OUm-JEZSiFa9enoZp-Jysa54Q
> 
> https://answers.sap.com/questions/424754/how-to-merge-columns-when-exporting-crystal-report.html?fbclid=IwAR0WjV8zsw_6Fd5OG3s-BNCyzbVuYToHD1xCMIgh0O1mNRFIqbEXSCrlcUA
> 
> https://stackoverflow.com/questions/28045209/can-grow-proprity-of-a-crystal-report-field-doesnt-push-down-lines-correctly?fbclid=IwAR2KEHM-rtmA-FHfun3NrsS_rDZLdVotuiy-14u_u7ih7vbgcjLsUoGQejA

## For pdf manipulation write
After the test, I rank the tool from 1 to bigger number, 1 is the most perferable.
1. puppeteer/puppeteer, PejmanNik/puppeteer-report
2. Crystal Report
3. iText7
4. Jasper Report