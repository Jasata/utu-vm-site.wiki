# Visualization Elements

<link rel="stylesheet" href="https://jasata.github.io/utu-vm-site/html/css/common.css">
<link rel="stylesheet" href="https://jasata.github.io/utu-vm-site/html/css/subpage.css">


## Tab Structure

**Criteria**
* Clean implementation in HTML
* No visual bugs (failures to apply style changes on certain conditions etc.)
* Responsive
* Supports tabs-in-tabs without falling apart
* Supports # navigation (opening https://server/page#tab) by scrolling to the location and opening the tab.

Initial attempt to use pure CSS based solution were proven inadequate (or at least cumbersome) for pages that need more than one tab structure. Boostrap components are pretty good quality, but using them is such a mess - contrary to the design principles of this site solution, which aims to keep the HTML clean and easy to read and edit.

After spending over half a day searching for JQuery based solutions and finding **zero** candidates meeting my criteria, I chose one of the simplest I could find: [CardTabs](https://github.com/blekerfeld/CardTabs) by Blekerfeld:

* Not responsive
* Tabs-in-tabs bugs, especially if sub tabs share the same name as any of the parent tabs
* Tracks active tab with class name 'active' (HUGE risk of having a class of that name already somewhere else)
* Does not support # navigation.

Selected implementation basically ticks only two boxes; simple and does not bug (unless tabs-in-tabs are attempted)... and yet, it was the best that could be found for two reasons:

1. Due to its remarkable simplicity, it will be easy to fix and modify.
2. It doesn't malfunction in the type of use this site now needs. Sure, that's technical debt for the future, but I am willing to live with that.

### Resources

1. [CardTabs GitHub Repository](https://github.com/blekerfeld/CardTabs)
2. [Skeletabs](https://www.jqueryscript.net/demo/Accessible-Responsive-jQuery-Tabs-Plugin-Skeletabs/#skltbsResponsive1) from where responsiveness should be copied, if need arises. Watch out though - this one has visual bugs!
3. [FullWidthTabs](https://github.com/codrops/FullWidthTabs) - Just something to keep in mind, just in case... See also [CoDrops](https://tympanus.net/codrops/2014/03/21/responsive-full-width-tabs/).
4. [Responsive Tabs](http://jellekralt.github.io/Responsive-Tabs/) promises most features, but is buggy as hell. Something useful could be extracted from it though.


## Tables

This site implements two distinct types of tables. **First is a custom pure CCS solution that deconstructs a table into block elements in a media query**, also prefixing TD's with label strings, creating the effect of transforming the table completely. This is suitable for static data and listings that do not need sorting or other advanced features.

**Data and feature heavy tables** are implemented with [DataTables](https://datatables.net/). It is the very opposite of simple and its usage requires a lot of patience - however, the features and quality (no outstanding bugs affecting basic use) are unbeatable. It also interacts nicely with REST API, allowing us to make a clean separation between middleware and UI components.

NOTE: Datatables require additional module to be [responsive](https://datatables.net/extensions/responsive/examples/column-control/classes.html).


## Showme

This is merely a styled DETAILS tag. Usage is simple:

```html
    <details class="showme">
        <summary>Show me the requirements</summary>
        ...
    </details>
```

## Shoutbox

Bordered block element that is intended to draw user attention to an important item/information:

```html
    <div class="shoutbox">
        <i class="fa fa-exclamation-triangle"></i>
        <div>You must have enabled virtualization (VT-x or AMD-v) from your BIOS. Please refer to <a href="getting_started.html">Getting Started</a> for details.</div>
    </div>
```
**The below should be rendered in the relevant style:**

<div class="shoutbox">
    <i class="fa fa-exclamation-triangle"></i>
    <div>You must have enabled virtualization (VT-x or AMD-v) from your BIOS. Please refer to <a href="getting_started.html">Getting Started</a> for details.</div>
</div>


### Customer Testimony (quote)

Note that the SPAN and I tags are both necessary. SPAN will create the 1 px line and the I tag will hide it where the giver-of-testimonial is written.

```html
<blockquote>Adopting virtual machines in my course has eliminated the need to give personalized support in getting the required software installed and running. Not only is this a great relief personally, it also allows the course to move forward much faster and the reception among students has been very positive.
<span class="author"><i>Teacher of DTEK2041</i></span>
</blockquote>
```
