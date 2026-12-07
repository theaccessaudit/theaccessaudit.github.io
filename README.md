# The Access Audit — published site

Static marketing site for **The Access Audit**, an independent WCAG 2.1 AA
website accessibility audit service (Aaron Siebold).

Live at https://theaccessauditor.com/ (Cloudflare Workers, built from this
repository on each push). GitHub Pages serves the same files at
https://theaccessaudit.github.io/ as a backup copy.

No build step and no dependencies. The only script is Cloudflare Web
Analytics (cookieless visit counts); each page's Content-Security-Policy
allows that one script host and nothing else.

`sample-report.html` is a real, unedited report produced by the audit
pipeline, run against our own deliberately broken demo store (`demo-store/`,
Northwind Ceramics).

Contact: aaron@theaccessauditor.com
