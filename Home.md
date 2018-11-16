# _elearn.js_ Wiki

Here we will present explanations and additional information on this script and its features. The Wiki is meant to be always up to date with the current state of the _master_ branch. Also check out the repository's _README_.

Most of this Wiki will be based on _HTML_, _JavaScript_ and _CSS_. Markdown is not supported by default. If you want to write your file in Markdown check out [atom-elearnjs and vsc-elearnjs](#atom-elearnjs-and-vsc-elearnjs).

## Table of contents

* [What is _elearn.js_?](#what-is-elearnjs)
* [Why use _elearn.js_?](#why-use-elearnjs)
* [atom-elearnjs and vsc-elearnjs](#atom-elearnjs-and-vsc-elearnjs)
* [markdown-elearnjs](#markdown-elearnjs)
* [Usage and Explanations](#usage-and-explanations)

## What is _elearn.js_?

The elearn.js script is meant to simplify the creation of an information based Website presented as a digital paper. It can be used for higher education and Open Educational Ressources.

## Why use _elearn.js_?

This project focuses on a simple presentation of information. It is Open Source ([license](https://github.com/elb-min-uhh/elearn.js#license)) and easy to write in HTML or Markdown (with our Atom-Package [atom-elearnjs](https://github.com/elb-min-uhh/atom-elearnjs/) or VSCode-Package [vsc-elearnjs](https://github.com/elb-min-uhh/vsc-elearnjs)). There are also extensions for simple inclusion of specific elements, like quiz or video elements:

* [quiz.js](https://github.com/elb-min-uhh/quiz.js)
* [elearnvideo.js](https://github.com/elb-min-uhh/elearnvideo.js)
* [clickimage.js](https://github.com/elb-min-uhh/clickimage.js)
* [timeslider.js](https://github.com/elb-min-uhh/timeslider.js)

## _atom-elearnjs_ and _vsc-elearnjs_

For the editor [Atom](https://atom.io) there is the package
[atom-elearnjs](https://github.com/elb-min-uhh/atom-elearnjs) and for
[Visual Studio Code](https://code.visualstudio.com) there is
[vsc-elearnjs](https://github.com/elb-min-uhh/vsc-elearnjs).
These packages convert Markdown files to HTML and PDF and are specifically
designed to use _elearn.js_ for styling and interactive elements.
Using them makes the creation of scripts more simple and fast.

## _markdown-elearnjs_

If you are a developer, check out [markdown-elearnjs](https://github.com/elb-min-uhh/markdown-elearnjs). This node.js package is the core of _atom-elearnjs_ and _vsc-elearnjs_. It is used for the actual markdown conversion. It offers simple functions to convert and extract everything necessary from the markdown code. This way you are able to build your own conversion tool and GUI without having to worry about the actual code conversion and _elearn.js_ specifics.

## Usage and Explanations

* [HTML-Document and language selection](HTML-Document) - include elearn.js in your HTML file
* [Settings](Settings) - change `elearn.js` settings
* [Sections and Content Overview](Sections) - usage of sections and content overview generation
* [Image Galleries](Image-Galleries) - include image galleries
* [Additional Elements](Additional-Elements) - additional elearn.js elements
* [Useful Hints](Useful-Hints) - hints for beginners or troubleshooting for specific problems

## Contributing - Technical Information

* [General Information](General-Information) - general and administrative information
* [Architecture](Architecture)
