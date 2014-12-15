# Overview
I originally needed to convert my native html5 canvas code to PDF.  I implemented a plugin to mimic the canvas and context2d, redirecting all calls to jsPDF.

The nice thing about this approach (versus embedding canvas images in PDF) is that all text is selectable, searchable, scalable, and the files are 1/4 the size.

As an added byproduct of this, general html5 canvas code can now be used to generate PDF files.

So for my next project (to convert HTML to PDF), I used a project that converts HTML to Canvas, but fed it the PDF Canvas instead of the HTML5 Canvas.  *It Worked :)*

# Examples
These are the 2 html2canvas examples provided on the html2canvas.js site, converted to use jsPDF.  It needs some work, but it cleanly divides the html rendering and the pdf rendering, using the PDF canvas as an adapter.

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/pdf.html

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/pdf2.html

Here are some more examples:

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/showcase_supported_html.html

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/showcase.html

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/tables.html

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/lists.html

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/auto_break.html

http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/html2pdf/examples/html2pdf/page_break.html