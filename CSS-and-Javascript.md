# Overview

Wondering "where do I put my CSS and Javascript?" This page is for you!

It's a little confusing but the golden rule is:

1. CSS (and images, fonts, etc) go in `app/assets`

1. Javascript goes in `app/javascript`

That's not confusing... what are you talking about?

Welp, it turns out that some CSS (and images, etc) live in `app/javascript`. You see,
we use the Rails Sprockets pipeline to bundle all assets, with the *exception* of 
Javascript. We use Webpacker to bundle Javascript. But a lot of our Javascript is
from `node.js` packages which have their own CSS (and other assets).

So put all custom CSS, images, etc into `app/assets` and put all Javascript in `app/javascript` - but you can import CSS from `node.js` packages in `app/javascript/stylesheets`. More details below,
but this article does a decent job of talking about Sprockets vs Webpacker in Rails:
https://rossta.net/blog/why-does-rails-install-both-webpacker-and-sprockets.html 

# CSS
Here is an overview of where our CSS lives and how it's structured. First we need to talk about layouts.

## Layouts
A layout is just that. It lays things out. Think of them as the core navigation for a page. Does it have a navigation bar at the top or on the side? Does it split the page into a sidebar and a main pane? Does it just have a single page that you scroll down? etc. 

In Rails, each layout is responsible for specifying all of the CSS and Javascript files that are needed. These are all in `app/assets/stylesheets/layouts`.

Most web applications have one or two layouts. We have 5 (actually 4)! Head over to `app/views/layouts` to see them. Here is an overview:

### application:
The default layout applied to all controllers and all other layouts. This isn't a real layout. It
is the root of all others and just adds the global stylesheets and Javascript. Generally, your controller
shouldn't use this layout directly.

### admin
All our admin pages linked from the home controller. Has staff admin tools and logout button in the navbar.

### accounts
All pages used for account access and management by an end-user. E.g. signup, forgot password, sign-in, etc.
Has a top navbar and footer that match the branding of https://bebraven.org

### lti_canvas
All pages shown inside an iframe in Canvas as part of our LTI Extension. It's a very basic, single pane, vertical layout

### content_editor
Our custom Content Editor with a right sidebar, two top tabs, a burger menu to select content, and a Save button in the navbar

## Structure
Ok, so we have 5 layouts (actually 4) over in `app/views/layouts` that actually lay ... out the HTML. Each layout links in the corresponding stylesheet for it found over in `app/assets/stylesheets/layouts` and each layout stylesheet is responsible for specifying all of the other component stylesheets that are bundled together into a single CSS file for production.

### So where do I put my CSS?

**Is it only used for a single controller?** - put it in `app/assets/stylesheets/<your_controller>`

**TODO** talk about the `shared` dir for things that can be used across different layouts. Esp. `style.css` which
is where our Braven branding common styles, like fonts, should go that apply to all HTML elements. Don't put things that target a particular class or ID in here.

**TODO** talk about how all CSS targeted at a particular controller will go at the top level of
app/assets/stylesheets and be named to match the controller.

**TODO** talk about react. Where does that CSS go?

# Javascript
**TODO**

A note about `app/javascript/stylesheets/application.scss` - all custom
CSS should go in `app/assets` however some node.js modules have their own
CSS and other assets. This file lets us import their CSS. In order to use it,
you must use a `stylesheet_pack_tag` instead of a `stylesheet_link_tag` (Sprockets pipeline)
in your view or layout.