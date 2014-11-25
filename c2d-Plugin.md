The c2d plugin allows the use of the HTML5 CanvasRenderingContext2D interface to add content to your PDF.
The current implementation offers addition native methods that are not included in jsPDF including arc, and the ability to save and restore contexts.

# Usage
The plugin creates a c2d object in the pdf.

    var pdf = new jsPDF('p', 'pt', 'letter');
    var c2d = pdf.c2d;

After obtaining the c2d object, you can use it.

    c2d.setFont("10pt times bold");
    c2d.fillText("Hello PDF", 20, 20);

    c2d.setFillStyle('#00ff00');
    c2d.fillRect(20, 20, 50, 50);

For information on using the c2d methods, see http://www.w3.org/TR/2dcontext/

You can see a live example here: http://htmlpreview.github.io/?https://github.com/Flamenco/jsPDF/blob/c2d/test/test_context2d.html

# Supported Methods

## Context Stack
* save
* restore

## Drawing
* fillRect
* strokeRect
* clearRect
* fillText
* drawImage

## Path Based
* moveTo
* lineTo
* arc
* stroke
* fill
* beginPath

# Unsupported Methods
* strokeText (fillText is called instead)
* endPath

# Issues
* setFillStyle and setStrokeStyle only support #000000 notation.
* setFont only supports pt size 

    setFont('10pt times normal');