[← Adding Comic Pages](Adding-Comic-Pages) | [Uploading your Changes →](Uploading-your-Changes)

# Creating a Banner Image

The first thing your users see when they come to your website is the banner at the top of the screen. You should probably make one of your own. When you do, save it as a PNG, name it "banner.png", and copy it into the `your_content/images/` folder. That filename is case-sensitive, so make sure you name it exactly that.

This `images` folder is for your own personal use. It's recommended that you put any images here that you want to use in other parts of your website, like a cast page or your text posts.

# Editing the Colors and Layout of your Website

I did my best at making the default color scheme of comic_git as appealing to as many people as possible, but you will most likely want to change the color scheme to suit your own tastes and better reflect the art of the comic you're creating.

To change the colors of your website, you will want to edit the file `your_content/colors_and_layout/your_stylesheet.css`. This is a CSS file, and it is where things like text color, background color, font type, font style, and general layout of a website are defined. You can even define the width/height of your comic images here (by default, the comic images grow to fit the site width automatically while keeping their aspect ratio).

I've put the most basic and (hopefully) easy to understand settings in this file, and described what each does with a comment. Feel free to change these values to your heart's content, as it will be very hard to break your website by changing this file. Worst case, deleting this file will cause your browser to use the default colors for everything, which won't look horrible.

If you wish to change more complex things like the spacing between different elements in your website, you can look at `/src/css/style.css`. This contains all the style definitions that are less clear-cut or changing them and making them look good takes a lot of trial and error.

If you wish to drastically change the layout of the page, like place items in a more horizontal pattern, or move the navigation bar above the comic page, you can do that too! However, that will require editing the files in the `src/views/` directory directly. These are what's called [Jinja2 templates](https://jinja.palletsprojects.com/en/2.11.x/templates/), and they're used by the comic_git Python script to generate the HTML files you see when your website is fully published. See the [Advanced Tips](https://github.com/ryanvilbrandt/comic_git/wiki/Advanced-Tips#the-power-of-jinja2) section for more information on how to edit these templates.

# Adding a New Font

In addition to editing the colors of your website to create the look you want, you will probably also want to change the font. There are many ways to add a new font to a website, but the easiest way in comic_git is to import the font into your CSS file.

First, get access to the new font you want to add. For this example, I'll reference [Google Fonts](https://fonts.google.com/) and the Roboto font. If you wish to add this font to your website, you want to go that font family on the Google Fonts website, [open up the sidebar](https://fonts.google.com/specimen/Roboto?sidebar.open=true&selection.family=Roboto), and select the Embed tab. This will show you something like the following:

```
<link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
```

What you want from this is the URL that will let you access the font: `https://fonts.googleapis.com/css2?family=Roboto&display=swap`

Next, open up `your_content/colors_and_layout/your_stylesheet.css` and put the following line somewhere near the top of the file, above any place in the file where you might want to apply your font to a CSS style.

```
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');
```

After that, that font is accessible by any of the CSS styles in `your_stylesheet.css`! You can apply it to all the text in your &lt;body&gt; tag, for example (that's the main text on your website):

```
body {
    font-family: 'Roboto', sans-serif;  /* The font of all the text on all pages */
    ...
```

You can also use font files that you have downloaded or created. For example, if you managed to download Roboto as the file `Roboto.ttf` and made the directory `your_content/fonts/` to put it in, you could import that font in your CSS file like so:

```
@import url('../your_content/fonts/Roboto.ttf');
```

# Adding Text Before or After Each Comic Post

Each comic page allows for its own text post to accompany the comic below the image. However, you may prefer if every comic page was accompanied by some common text, like a plea to your readers to support you on Patreon. Fortunately, comic_git supports this out of the box.

To add some text that will show up before every comic post, add a `before post text.txt` file to the `your_content` directory. To add some text that will show up before every comic post, add an `after post text.txt` file to the `your_content` directory. Both files support both [Markdown](https://daringfireball.net/projects/markdown/syntax) and HTML formatting.

# Adding a Favicon to Your Website

Look at the tab for this webpage in your browser right now. You see that black circle with a cat silhouette in the middle? That's called a favicon. It helps users distinguish between different browser tabs at a glance.

comic_git comes with a favicon already created and configured. It's recommended that you replace this with your own favicon. To create a favicon, you can use an online favicon generator, like [this one](https://www.favicon-generator.org/). You will want to create or pick a square image. You can resize this image yourself down to 16x16, or let the website do it for you.

Once the favicon is generated, make sure it's named `favicon.ico` and replace the file of the same name with that one in the root directory of your website. Then, you're done!

# Creating your own Webpages

The index, archive, and tagged pages are fine and dandy, but you'll probably want extra web pages on your site. Doing so is relatively easy. The simplest method is to create a regular page out of HTML, place it in the `src/templates/` directory, and [add the file name](Editing-your-Comic-Info#pages) to the [Pages] section of your comic_info.ini file. For example, if you're creating a `cast.html` file, you should add the line `cast = Cast Page`.

However, if you wish to make use of the true power of comic_git, you'll want to make a [Jinja template](https://jinja.palletsprojects.com/en/2.11.x/templates/) file. Jinja is an incredibly powerful tool that lets you create files that can be converted into HTML files using for loops, if/else blocks, and variables acting as placeholders for values passed in by the comic_git script. I've done my best to comment the existing template files in the `src/templates` directory to help clarify how to use Jinja for anyone curious enough to go poking around. 

The easiest way to make your own Jinja template is to copy an existing template file like `comic.tpl`, rename it, edit it to what you like, and [add the file name](Editing-your-Comic-Info#pages) to the [Pages] section of your comic_info.ini file. 

For more information on the details of Jinja and the variables available to your templates when they're built, see [Advanced Tips](Advanced-Tips#the-power-of-jinja2).

[← Adding Comic Pages](Adding-Comic-Pages) | [Uploading your Changes →](Uploading-your-Changes)