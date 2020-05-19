[← Adding Comic Pages](Adding-Comic-Pages) | [Uploading your Changes →](Uploading-your-Changes)

# Creating a Banner Image

The first thing your users see when they come to your website is the banner at the top of the screen. You should probably make one of your own. When you do, save it as a PNG, name it "banner.png", and copy it into the `your_content/images/` folder. That filename is case-sensitive, so make sure you name it exactly that.

This `images` folder is for your own personal use. It's recommended that you put any images here that you want to use in other parts of your website, like a cast page or your text posts.

# Adding a Favicon to Your Website

Look at the tab for this webpage in your browser right now. You see that black circle with a cat silhouette in the middle? That's called a favicon. It helps users distinguish between different browser tabs at a glance.

comic_git comes with a favicon already created and configured. It's recommended that you replace this with your own favicon. To create a favicon, you can use an online favicon generator, like [this one](https://www.favicon-generator.org/). You will want to create or pick a square image. You can resize this image yourself down to 16x16, or let the website do it for you.

Once the favicon is generated, make sure it's named `favicon.ico` and replace the file of the same name with that one in the root directory of your website. Then, you're done!

# Creating your own Webpages

The index, archive, and tagged pages are fine and dandy, but you'll probably want extra web pages on your site. An example "extra" page has been provided to help: `cast.html`. This file is almost completely static, meaning it doesn't do as much "smart" loading of content as other pages do, like `index.html` or `archive.html`. What's in the HTML file is what is shown in the browser. 

There are a few exceptions. The HTML file uses the `load_title()` and `load_links_bar()` JavaScript functions to load the web page title and links bar respectively. It also includes the `init_accordions()` text which allows the collapsible text on the page to work.

If you wish to make your own webpage, it's recommended that you copy `cast.html` and use that as a template. If you end up not using collapsible text, you can delete `init_accordion()` from the file. However, you can also delete the `<script>` block itself entirely if you wish, and define the webpage title and links bar in the file itself. It's your website, no one can tell you what to do!

# Editing the Colors and Layout of your Website

I did my best at making the default color scheme of comic_git as appealing to as many people as possible, but you will most likely want to change the color scheme to suit your own tastes and better reflect the art of comic you're creating.

To change the colors of your website, you will want to edit the file `your_content/colors_and_layout/your_stylesheet.css`. This is a CSS file, and it is where things text color, background color, font type, font style, and general layout of a website is defined. 

I've put the most basic and (hopefully) easy to understand settings in this file, and described what each does with a comment. Feel free to change these values to your heart's content, as it will be very hard to break your website by changing this file. Worst case, deleting this file will cause your browser to use the default colors for everything, which won't look horrible.

If you wish to change more complex things like the spacing between different elements in your website, you can look at `/dont_touch_this/css/style.css`. This contains all the style definitions that are less clear-cut or changing them and making them look good takes a lot of trial and error.

If you wish to drastically change the layout of the page, like place items in a more horizontal pattern, or move the navigation bar above the comic page, you can do that too! However, that will require editing the index.html file directly. On the upside, the index.html file is very simple, and contains simple <divs> that act as placeholders for all the data that gets loaded into the page when it loads, so moving these elements around is easy and worth trying out.

If you wish to change the layout to be anything other than top-to-bottom oriented, I recommend looking into HTML tables and <span> tags.

[← Adding Comic Pages](Adding-Comic-Pages) | [Uploading your Changes →](Uploading-your-Changes)