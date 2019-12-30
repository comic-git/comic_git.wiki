# Naming Your Website

If you've been going through these help files in order, you may have noticed that while you have a working website with a comic page of your very own, it still has the wrong title. You can give it the proper title by opening up `your_content/comic_info.json` in a text editor. It will look something like below:

```
{
  "name": "Example Comic",
  "author": "Person McSample"
}
```

Update `name` to the comic name you want to use. This will show up in the title bar of all your web pages from now on. For example, when browsing through your comic pages, the title bar will say "<name of comic page> - <name of comic>".

# Creating a Banner Image

The first thing your users see when they come to your website is the banner at the top of the screen. You should probably make one of your own. When you do, save it as a PNG, name it "banner.png", and copy it into the `your_content/images/` folder. That filename is case-sensitive, so make sure you name it exactly that.

This `images` folder is for your own personal use. It's recommended that you put any images here that you want to use in other parts of your website, like a cast page or your text posts.

# Adding a Favicon to Your Website

Look at the tab for this webpage in your browser right now. You see that black circle with a cat silhouette in the middle? That's called a favicon. It helps users distinguish between different browser tabs at a glance.

comic_git comes with a favicon already created and configured. It's recommended that you replace this with your own favicon. To create a favicon, you can use an online favicon generator, like [this one](https://www.favicon-generator.org/). You will want to create or pick a square image. You can resize this image yourself down to 16x16, or let the website do it for you.

Once the favicon is generated, make sure it's named `favicon.ico` and replace the file of the same name with that one in the root directory of your website. Then, you're done!

# Customizing the Archives

Good news! The archive page is created automatically! Just click the "Archive" link in your links bar and you can see all the comic pages you created.

*How* your archives are displayed takes a little bit of setup. Decide how you want your archives to be categorized, then see below for the instructions on how to do so.

### I want one big list of all my pages.

Easy! Just delete `/yourcontent/archive_sections.txt`.

If you think you might want sections later, you can instead open `/yourcontent/archive_sections.txt` and delete the text inside so it's a blank file. This way the file is still there when you want to add sections as shown below.

### I want to categorize by sections / chapters / books / etc.

Open `/yourcontent/archive_sections.txt`. Delete the sample text so you have a blank file.

Next, simply write the different sections you're breaking your comic into. For example:

```
Chapter 1
Chapter 2
Chapter 3
Chapter 4
```

Save and close the file when you've added your sections.

Next, the `info.json` file for each of your comic pages must include the section it belongs in as one of the tags. See [Edit the Comic Data](https://github.com/ryanvilbrandt/comic_git/wiki/Uploading-Comic-Pages#edit-the-comic-data) for information on accessing the `info.json` file. For example, page 001's file might look like this:

```
{
  "title": "Page 1",
  "post_date": "November 27, 2019",
  "filename": "Page_001.png",
  "alt_text": "The journey begins!",
  "tags": ["Chapter 1", "Sample", "Example"] <--- Note "Chapter 1" here
}
```

Do this for each page. Once complete, the archives page will automatically create the sections containing the pages you specified.

### Caveats / TLDR

You must add the section to both `/yourcontent/archive_sections.txt` and as a tag in each `info.json` for the archives to display correctly.

If you add a section but **don't** add the corresponding tag to your pages, you will have an empty section listed on your archives page.

If you add the tag to your pages but **don't** add the section, the pages will not be displayed on the archives page.

# Editing the Links Bar

Underneath the banner image on every page in the links bar. This is what contains links to all the different pages on your website and lets the user easily navigate between them. You will want to edit these links to suit your own needs. 

To do so, edit the `links_bar.html` file. You will see something that looks like this:

```
<a class="link-bar-link" href=".">Home</a>
&nbsp;|&nbsp;
<a class="link-bar-link" href="cast.html">Cast</a>
&nbsp;|&nbsp;
<a class="link-bar-link" href="archive.html">Archive</a>
&nbsp;|&nbsp;
<a class="link-bar-link" href="http://shop.tamberlanecomic.com/">Shop</a>
&nbsp;|&nbsp;
<a class="link-bar-link" href="https://www.patreon.com/tamberlane/posts">Patreon</a>
```

These are example links, showing how you should reference your home page, other web pages on your site, as well as external pages. The `&nbsp;|&nbsp;` between each link are used as visual separators and can be edited or left alone to suit your tastes.

To make your own link, copy and paste one of the lines starting with `<a`. Change the value of the `href` attribute to be the URL of the page you want to link to, and the part just before the `</a>` to be the text you want to show up on your website. It's recommended that you keep the text short and descriptive. One word is best, if you can manage it.

When you copy a line, make sure you keep the `class="link-bar-link"` attribute. This is what tells the website how to style the links. More on this will be covered in the [Editing the Colors and Layout of your Website](Customizing-Your-Website#editing-the-colors-and-layout-of-your-website) section.

One thing you'll definitely want to do is delete the link to the `Cast` page. This is purely an example web page, and is described in more detail in [Creating your own Webpages](Customizing-Your-Website#creating-your-own-webpages). You can also edit that page if you wish to suit your needs. That's what it's there for.

# Creating your own Webpages

The index, archive, and tagged pages are fine and dandy, but you'll probably want extra web pages on your site. An example "extra" page has been provided to help: `cast.html`. This file is almost completely static, meaning it doesn't do as much "smart" loading of content as other pages do, like `index.html` or `archive.html`. What's in the HTML file is what is shown in the browser. 

There are a few exceptions. The HTML file uses the `load_title()` and `load_links_bar()` JavaScript functions to load the web page title and links bar respectively. It also includes the `init_accordions()` text which allows the collapsible text on the page to work.

If you wish to make your own webpage, it's recommended that you copy `cast.html` and use that as a template. If you end up not using collapsible test, you can delete `init_accordion()` from the file. However, you can also delete the `<script>` block itself entirely if you wish, and define the webpage title and links bar in the file itself. It's your website, no one can tell you what to do!

# Editing the Colors and Layout of your Website

I did my best at making the default color scheme of comic_git as appealing to as many people as possible, but you will most likely want to change the color scheme to suit your own tastes and better reflect the art of comic you're creating.

To change the colors of your website, you will want to edit the file `your_content/colors_and_layout/your_stylesheet.css`. This is a CSS file, and it is where things text color, background color, font type, font style, and general layout of a website is defined. 

I've put the most basic and (hopefully) easy to understand settings in this file, and described what each does with a comment. Feel free to change these values to your heart's content, as it will be very hard to break your website by changing this file. Worst case, deleting this file will cause your browser to use the default colors for everything, which won't look horrible.

If you wish to change more complex things like the spacing between different elements in your website, you can look at `/dont_touch_this/css/style.css`. This contains all the style definitions that are less clear-cut or changing them and making them look good takes a lot of trial and error.

If you wish to drastically change the layout of the page, like place items in a more horizontal pattern, or move the navigation bar above the comic page, you can do that too! However, that will require editing the index.html file directly. On the upside, the index.html file is very simple, and contains simple <divs> that act as placeholders for all the data that gets loaded into the page when it loads, so moving these elements around is easy and worth trying out.

If you wish to change the layout to be anything other than top-to-bottom oriented, I recommend looking into HTML tables and <span> tags.