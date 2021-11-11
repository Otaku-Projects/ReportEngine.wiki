# Puppeteer Official Documentation
Repeating header/footer in Puppeteer is inconvenience for me.

I tried another called [Puppeteer Report](https://github.com/PejmanNik/puppeteer-report#readme)

Both syntax is similar but slightly difference

## Interactive Documentation
[Interactive Documentation](https://pptr.dev/) provide better navigation, allows search , and consolidated the historical API version (since v0.9.0).

1. Generate screenshots and PDFs of pages.
1. Crawl a SPA (Single-Page Application) and generate pre-rendered content (i.e. "SSR" (Server-Side Rendering)).
1. Automate form submission, UI testing, keyboard input, etc.
1. Create an up-to-date, automated testing environment. Run your tests directly in the latest version of Chrome using the latest JavaScript and browser features.
1. Capture a timeline trace of your site to help diagnose performance issues.
1. Test Chrome Extensions.

## Plain Text Documentation
if more prefer the plain text api doc, please read:
[Puppeteer API Tip-Of-Tree](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#pagepdfoptions)
- [class: Page](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#class-page)
  - [page.pdf([options])](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#pagepdfoptions)
  - [page.setDefaultTimeout(timeout)](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#pagesetdefaulttimeouttimeout)
  - [page.createPDFStream([options])](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#pagecreatepdfstreamoptions)
- [class: Browser](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#class-browser)
- [class: Puppeteer](https://github.com/puppeteer/puppeteer/blob/main/docs/api.md#class-puppeteer)


## Supplementary examples / reference
Plus something common features you want in the printing result, please read the supplementary examples like

[How to print pages/ page numbers/pagination in pdf puppeteer? #5345](https://github.com/puppeteer/puppeteer/issues/5345)
- displayHeaderFooter, headerTemplate, footerTemplate
- inline css for increase the font size
- inline css for absolute positioning

[Create PDFs with Node.js and Puppeteer](https://reverentgeek.com/create-pdfs-with-node-js-and-puppeteer/)
- run js to execute Puppeteer in console/command prompt

[Convert web pages into PDFs with Puppeteer and NodeJS](https://livecodestream.dev/post/convert-web-pages-into-pdfs-with-puppeteer-and-nodejs/)
- run js in node
- build a web service(API) to generate and respond PDFs from URLs

# Puppeteer-Report Official Documentation
## Readme
[Puppeteer Report README.md](https://github.com/PejmanNik/puppeteer-report)

- customize the default header, footer, and pagination
- use JavaScript code to apply customization in the converting process