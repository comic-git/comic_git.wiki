* [Testing your Website on your own PC](#testing-your-website-on-your-own-pc)
* [Adding Social Media Previews](#adding-social-media-previews)
* [Adding an RSS feed](#adding-an-rss-feed)

The tips and instructions given below require more than the basic level of technical knowledge the rest of this projects requires. You will need to be comfortable using unfamiliar programs, editing HTML files, or running Python scripts. However, I've worked to make the instructions below as friendly, clear, and painless as possible, and you will hopefully get great benefit from them if you put in the effort.

# Building your Website on your own PC

While it's very convenient that GitHub can build and deploy your website itself with no further required input from you, 

# Testing your Website on your own PC

Making a change to your website, committing the changes, uploading the changes, and waiting for them to show up on github.io can be a long and tedious process, especially when you're making changes that require a lot of tweaking. A better way to develop your website would be if you could see the changes immediately after you make them in your own web browser without having to upload them first.

Unfortunately, modern web browsers have mechanisms in place to prevent what's called [Cross-site Scripting attacks](https://www.owasp.org/index.php/Cross-site_Scripting_(XSS)), so you can't just double-click on your index.html file for example and have it work in your web browser. You will need to run an HTTP server on your local machine to serve your website for it to work properly.

Fortunately, there are many ways to do this. One of the easiest ways is to install the [Web Server for Chrome](https://chrome.google.com/webstore/detail/web-server-for-chrome/ofhbbkphhbklhfoeikjpcbhemlocgigb/related?hl=en) extension.

Once it's installed, click the `Launch App` button, and a dialog window should come up.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/advanced_tips/web_server_dialog.png" width="500px">

Take note of the **CHOOSE FOLDER** button, the switch underneath it, and the hyperlink under **Web Server URL(s)**. You do not need to worry about any of the other settings.

When the app launches, the switch is blue, meaning that the app is currently serving the default folder as a web page. This is not going to be the folder you want, so click the blue switch so it turns gray. This will disable the web server.

Click the **CHOOSE FOLDER** button, and navigate to where you have your comic repository saved. Select the directory your comic repository folder is in (NOT the folder of the comic repository itself). For example, if you have your comic repository at `C:\Users\username\Documents\GitHub\my_comic`, you should select the folder `C:\Users\username\Documents\GitHub`. This is because on github.io, your comic repository is not at the "root directory" of your server space, but rather in its own directory. This will give your local web server a similar setup, and keeping your development space as similar to your production space as possible is good practice.

Once you've selected your folder, click the switch to turn it blue again. Then click the hyperlink under **Web Server URL(s)**. This will open up a web browser pointing to http://127.0.0.1:8887/. Add your comic name on the end (e.g. http://127.0.0.1:8887/my_comic/) and you should see your web comic appear.

Voila! Now as soon as you save changes to any of your website files, you should be able to refresh that web page and see them without having to upload to GitHub. If you make changes to any CSS or Javascript files, you may need to **force refresh** the page to force your browser to load those files again. This is usually done with Ctrl-F5.

# Adding Social Media Previews

Have you ever shared a link on Facebook, Twitter, Discord, etc. and a preview of the page appeared below the link? You can do the same thing with your comic!

The method of doing this is defined by the [Open Graph Protocol](https://ogp.me/). Unfortunately, the method by which comic_git loads its data means this cannot be done automatically for you. Fortunately, adding this info to your own comic is very simple.

You will have to edit your index.html file and add a `prefix` attribute to the `html` tag, as well as several `meta` tags in the `head` block defining the metadata. It will look something like below:

```
<html lang="en" prefix="og: http://ogp.me/ns#">
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" type="text/css" href="dont_touch_this/css/style.css">
    <meta property="og:title" content="My Comic" />
    <meta property="og:description" content="A comic I decided to make because I was bored" />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://username.github.io/comic_name/" />
    <meta property="og:image" content="https://username.github.io/comic_name/your_content/images/preview_image.png" />
    <meta property="og:image:width" content="100px" />
    <meta property="og:image:height" content="100px" />
```

`og:image` should be a small image to represent the webcomic at a glance, often a close-up of the main character or the logo. If you want it to be a thumbnail of the current comic page, you will need to make the file yourself and upload it to a static location, for example `your_content/images/latest_comic_thumbnail.png`.

You can see an example of how the preview of your comic will be presented by plugging your URL into [Facebook's Sharing Debugger](https://developers.facebook.com/tools/debug/sharing/).

# Adding an RSS feed

Many users prefer to read their web comics through an RSS feed. Building an RSS feed as part of publishing your comic is simple.

## Edit your comic_info.ini file

Look for the `[RSS Feed]` section in your comic_info.ini file. It should look something like below:

```
[RSS Feed]
Build RSS feed = False
Language = en-us
Image = your_content/images/banner.png
Image width = 100
Image height = 36
```

Set `Build RSS Feed` to `True`. Fill out all the other fields as needed:

* **Description:** A short description, no more than a few sentences. This will appear underneath the name of your comic in RSS feed readers.
* **Language:** The language your comic is written in, usually the two-letter code for your language. For example, "English" would be "en", or "United States English" for "en-US". See a list of acceptable language codes [here](http://backend.userland.com/stories/storyReader$16).
* **Image:** The relative path to an image you want to represent your website. A banner can do, but something small around 100x100 px is best.
* **Image width:** The width of the image defined in the Image option above.
* **Image height:** The height of the image defined in the Image option above.

## Enable your RSS feed on GitHub pages

To let other websites access your feed.xml file, you need to set a Theme for your GitHub Page, in your GitHub repository settings, just beneath where you first enabled publishing your repository to GitHub Pages.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/advanced_tips/choose_a_theme.png"></kbd><br>

It doesn't matter what theme you choose, as it is not used by comic_git, but for some weird reason GitHub Pages requires it anyways to properly serve your feed.xml file.

## Add a way for users to subscribe to your feed

The most common way is to add a link in your Links Bar to the feed.xml file. The text can be simply `RSS` or a [RSS feed symbol](https://www.google.com/search?q=rss+feed+symbol).

## Publish your comic

And you're done! Your RSS feed file will be created the next time you update your comic, and it will be kept automatically updated alongside your comic.