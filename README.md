# harrylaucngd.github.io

The stable SOUR link is https://harrylaucngd.github.io/sour/.
It redirects to `sour/paper.pdf` and opens the PDF in the browser.
Browsers with JavaScript disabled can use the "Open the SOUR PDF" link.

To switch to the arXiv preprint, change the `href` of `pdf-link` in
`sour/index.html` from `./paper.pdf` to `https://arxiv.org/pdf/ARXIV_ID`,
then commit and push to the GitHub Pages publishing branch.
The shared `/sour/` URL stays the same; the browser address bar shows the
destination PDF URL after the redirect.
