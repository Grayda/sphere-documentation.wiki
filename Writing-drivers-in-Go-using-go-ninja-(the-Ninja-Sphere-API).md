**This document is still being written. It's not ready for primetime and will change**

This document will focus on how to write and debug a driver on the Ninja Sphere (or on a local development machine). For information on setting up a development environment, please consult [[LINK TO PAGE HERE]]. For developing in other languages, please see [[LINK TO OTHER PAGE HERE]]

This page assumes you've got Go installed and set up for cross-compiling

**Tools used in this document**

 * [[Atom|http://atom.io]]
 * [[go-plus|https://atom.io/packages/go-plus]] for Atom (you can install this through [[Atom's package manager|https://atom.io/docs/v0.186.0/customizing-atom#installing-packages]])
 * [[autocomplete-plus|https://atom.io/packages/autocomplete-plus]] (also installable through Atom)
 * Ubuntu Linux 14.04 LTS (though this will also work on any machine that allows compiling for ARM processors)
 * Go version 1.4 (though may be compatible with older versions)
 * ssh and scp ([[PuTTY and PSCP|http://www.chiark.greenend.org.uk/~sgtatham/putty/]] will work for Windows)

**Getting started**
 * Download go-ninja with `go get github.com/ninjasphere/go-ninja`