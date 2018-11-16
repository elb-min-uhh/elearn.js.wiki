# Architecture

The script started as a small paging script and grew from that. In multiple
refactorings it was tried to get or keep the code as clean as possible while
still support as much browsers as possible.

## Browser Support

Using ECMAScript version 5 the important browsers are supported. Some single
functions might be unsupported by specific browsers, but at least *Chrome*,
*Firefox and *Safari* are fully supported. The script was also tested with
*Internet Explorer 11* and *Edge* to support the main features.

## Structure

The focus lies on the actual script `elearn.js`. In it a public variable
`eLearnJS` is defined containing all functions and values. This is actually done
as simple JavaScript object without any object creation. This variable is meant
to be used for everything within and outside of the script scope.

There is no separation of public and private functions because of the initial
simplicity of the script. It was never added even though it is not generally
necessary to keep every function and value public.

Comments might still be german if not updated already. The goal is to get the
completely english.

### Sections in the script

The script is structured into logical sections. There might be functions
unsorted within.

* Global Variables
* `window.onPopState`
* Document ready listener - this starts the script initialization
* Initializers - functions run once after loading
* Localization - all functions necessary for localization
* Basics - general functions not sorted into bigger sections
* Back Button scripts
* Section Scripts - functions for section navigation and general progress
display
* Content Overview (in HTML document) and Section Overview (in navigation bar)
* Side Menu and functions run from the side menu
* Image Galleries
* Tooltips (help icon in the navigation bar)
* Text elements
    * Hideables
    * Tabbed Boxes
    * Hover Infos
* Helpers - meant to be simple private functions
* Touch - everything with touch functionality (Section Swiping, Image Galleries)
* Included minified QR Code generator
* Included minified ResizeSensor
