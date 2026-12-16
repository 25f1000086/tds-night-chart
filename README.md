# Daily revenue report

`report.json` holds the exact daily revenue (whole US dollars) for the 12 dates, D01 to D12, shown on the chart.

The chart draws only approximate point heights. The exact value of each date appears in its tooltip as
an image of pixel-font digits. Those images are embedded in the page. I enlarged them in the browser,
read them by eye, and then checked the reading with a script (see `extract.txt`):

- every occurrence of a digit has an identical bitmap, and no two digits share a bitmap;
- each value agrees with the height at which its point is plotted (value / 5000, rounded).
