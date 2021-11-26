Create mac dictionary from MDX

    wikit dict --create --output test/macmillan.dictionary ~/Downloads/macmillan.mdx

Create mac dictionary from text(mdx soure file)

    wikit dict --create --output test/demo.dictionary test/demo.txt

The format used in mac is XHTML rather than HTML. As a result, you may encounter some errors such as

       parser error : Couldn't find end of Start Tag link
       <link  href="concise_bing.css" rel="stylesheet" type="text/css"

and the link tag may look like

       <link  href="concise_bing.css" rel="stylesheet" type="text/css">

or

       <link  href="concise_bing.css" rel="stylesheet" type="text/css" //>

In the case above, the error is caused by the not self-enclosing tag `<link>`, the right content in XHTML
style is showed below

       <link  href="concise_bing.css" rel="stylesheet" type="text/css" />

To solve the problem, you can change the intermedia text file(in fact, it is the MDX source) whose name
is `${MDX_NAME}_wikit.txt` where `{MDX_NAME}` is your MDX file name. And it could be found in the same
directory of your MDX file. Let's say you have a MDX file located in `/path/to/mymdx.mdx`,
the corresponding text file will be `/path/to/mymdx_wikit.txt`. If you have trouble with XHTML,
you could change `/path/to/mymdx_wikit.txt` and run the build command again.
