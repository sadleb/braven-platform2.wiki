# Overview

Wondering "where do I put my CSS and Javascript?" This page is for you!

It's a little confusing, so it's worth writing up. The golden rule:

1. CSS (and images, fonts, etc) go in `app/assets`

1. Javascript goes in `app/javascript`

That's not confusing... what are you talking about?

Welp, it turns out there is some CSS (and images, etc) in `app/javascript`. You see,
we use the Rails Sprockets pipeline to bundle all assets, with the *exception* of 
Javascript. We use Webpacker to bundle Javascript. But a lot of our Javascript is
from `node.js` packages which have their own CSS (and other assets).

So put all custom CSS, images, etc into `app/assets` and put all Javascript in `app/javascript`
but import CSS from `node.js` packages in `app/javascript/stylesheets`. More details below,
but this article does a decent job of talking about Sprockets vs Webpacker in Rails:
https://rossta.net/blog/why-does-rails-install-both-webpacker-and-sprockets.html 

# CSS

## Layouts
**TODO:** talk about what a layout is Each layout is responsible for specifying all of the separate CSS files needed for the various features used in that layout into a single CSS file on production. These are all in `app/assets/stylesheets/layouts`. We currently have 5 layouts:

### application:
The default layout applied to all controllers and all other layouts. This
serves as the root for anything that is common across our entire application.
Generally, you shouldn't be using it directly.

### admin
All our admin pages linked from the home controller. Has staff admin tools and logout button in the navbar.

### accounts
All pages used for account access and management by an end-user. E.g. signup, forgot password, sign-in, etc.
Has a top navbar and footer that match the branding of https://bebraven.org
**TODO** Rename to account_access or something more better?

### lti_canvas
All pages shown inside Canvas inside an iframe as part of our LTI Extension. It's a very basic, single pane, vertical layout

### content_editor
Our custom Content Editor with a right sidebar, two top tabs, a burger menu to select content, and a Save button in the navbar

## Structure
**TODO** talk about the `shared` dir for things that can be used across different layouts. Esp. `style.css` which
is where our Braven branding common styles, like fonts, should go that apply to all HTML elements. Don't put things that target a particular class or ID in here.

**TODO** talk about how all CSS targeted at a particular controller will go at the top level of
app/assets/stylesheets and be named to match the controller.

# Javascript
**TODO**

A note about `app/javascript/stylesheets/application.scss` - all custom
CSS should go in `app/assets` however some node.js modules have their own
CSS and other assets. This file lets us import their CSS. In order to use it,
you must use a `stylesheet_pack_tag` instead of a `stylesheet_link_tag` (Sprockets pipeline)
in your view or layout.