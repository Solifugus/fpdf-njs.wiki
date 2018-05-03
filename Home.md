# Overview
The original version of this was written in PHP and it's documentation is at [http://fpdf.org](http://fpdf.org).  The history is that the PHP version was translated to Classic ASP (Jscript) and now I have translated that to work in Node.js. 

# Differences from PHP and Classic ASP Versions
While working through the code, I ran into a fair number of areas that did not match the PHP documentation.  I fixed a few of these as I came across them.  And, I extended it slightly to work with Express in Node.js.  I added the ability to add Express' response object (last parameter to either constructor or .Output() method).  This is to allow application of headers to output to the browser for inline PDF viewing or file download through the browser.  However, it is not tied necessarily to Express, as the .Output() method may also return the PDF as a string or write directly to a file.

# Compatibility
I tested this on Windows 10 and Debian Linux.  It works fine except that I have not tested all aspects of it.

# Current Status
It works, generally.  However, I have not tested every method and so there are bound to be some bugs to discover and fix as I run into them (or someone else does and lets me know).  

Things I know are not working are listed below.  These will be easy to fix but I haven't yet had the need and have so many other things to do.
* Compression
* Binary (inclusion of images)

# Roadmap
Most likely, I will just fix and add features as I come across them.  