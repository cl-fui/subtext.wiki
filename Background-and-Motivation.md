# SubText...  

## Background and Motivation

Don't you often wish you could **slap on an minimal user interface onto a project**?  The gap between a working piece of Lisp code and something that can stand on its own is enormous!  And it does not help that a Lisp environment is a glovebox inside Emacs talking to a Lisp image across a Swank connection.  Binding a key in Emacs (a whole other nightmare) does nothing for the Lisp project!

What I want is simple:  Bind a few keys, and maybe make some text clickable.  Not too much to ask, is it?

I tried to use McClim a couple of times, but it imposes too much Climminess.  Honestly, I cannot get past the font rendering (call me shallow, but it is so **horrifyingly ugly** that I cannot look at it without becoming upset).  I asked and begged the McClim team to fix font rendering, but apparently it is not a priority.  The medieval UI does not help either.

So, SubText.  As the name implies, underneath **text**, there is some plumbing.  Text is provided by GTK; plumbing is added on to GTK's management of buffers, marks and tags.  Result: text that is connected to Lisp code, in both directions.  Interaction with certain regions of text invoke Lisp methods; and the text displayed can be located in the buffer and modified by Lisp code.

This weekend project turned into a few months of (mostly) trying to figure out how to do this.  After a few unsuccessful attempts to use external interval trees of various kinds, I decided to just build onto the existing GTK mark and tag functionality (far from ideal, but good enough to test the concepts).  It was surprisingly hard to wrap my brain around some concepts, such as how to turn gtktextbuffer into a stream, deal with creating presentations and tagged areas before they actually exist in the buffer (promises!), dealing with adjoining tags and presentations (still problematic) etc.

Now that it sort of works - well enough for a simple demo - it's time to fix the really clunky parts...

