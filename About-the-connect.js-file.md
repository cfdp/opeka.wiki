`connect.js` is a browserifi'ed version of the script https://github.com/cfdp/opeka/blob/develop/nodejs/lib/browser.js. It has code from the modules `shoe` and `dnode` inlined. It is used for creating socket-communication between client and server. Only the last few lines of the file is not inlined code from the above mentioned modules.

When making changes to https://github.com/cfdp/opeka/blob/develop/nodejs/lib/browser.js it should be comppiled to a new `connect.js` via the Makefile https://github.com/cfdp/opeka/blob/develop/nodejs/Makefile.

The `browserify` module must be installed to do this.

Documentation for dnode: https://github.com/substack/dnode
Documentation for shoe: https://github.com/substack/shoe