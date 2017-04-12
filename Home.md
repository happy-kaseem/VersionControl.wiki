## Welcome to the VersionControl wiki!

I have started this Wiki to put some thoughts together about the great ProcessWire (PW) module [VersionControl developed by teppokoivula](https://github.com/teppokoivula/VersionControl). This in order to get some better understanding of the underlaying design and why some things don't work the way I thought they should.

The module is described in its [module page on processwire.com](http://modules.processwire.com/modules/version-control/). 
> This module uses hooks provided by ProcessWire to catch page edits and stores history data in a series of custom database tables, so that it can be later retrieved, reviewed, and restored.

VersionControl also provides tools to compare revisions with *diff* like functionality.

**Why do we need this module in PW?** PW as most CMS stores only the current, latest version of its content. If we want to be able to track changes and if possible return to previous revisions, we need something like VersionControl.

As described, the module stores the retrieved changes in four additional database tables and shows in the PW admin module the revision history of the page.

Let's look at a simple example, a page created with the values A = A1 and B = B1. Later A was changed to A2 and even later B was changed to B2.

Revision | Field A | Field B | Comments
---------|---------|---------|---------
3        |         |    B2   | Changed field B to B2 (this is the current version stored in PW)
2        |   A2    |         | Changed field A to A2
1        |   A1    |    B1   | Original page with A = A1 and B = B1

**How to restore a revision?** In order to restore a revision, VersionControl needs to take the current version of the page and apply all the revision up to the requested revision. Let's say we want to restore revision 2:
1. Clone the page currently stored in PW
2. Apply Revision 1
3. Apply Revision 2

In this way, we end up with a page with the fields A = A2 and B = B1.

**Why am I so interested in the VersionControl module?** I run a multi-language website on which multiple people provide information in their language and other people translate to other languages to reflect the changes. With VersionControl, I can provide the translators with the information they need to update their language version: They can see what has changed in the source language since they have made the last changes to the traget language and then translate the necessary.

This at least is the idea. I am not there yet, since I am still in the stage of trying to understand how the VersionControl module works. 