[← Uploading your Changes](Uploading-Your-Changes) | [Advanced Tips →](Advanced-Tips)

* [Adding Social Media Previews](#adding-social-media-previews)
* [Adding an RSS feed](#adding-an-rss-feed)
* [Google Analytics](#google-analytics)
* [Transcripts](#transcripts)

In previous pages, you've walked through how to make a very basic webcomic website using comic_git. However, comic_git supports many other features that are not described in the basic instructions. Some of these features were described in [Editing your Comic Info](Editing-your-Comic-Info) when the comic_info.ini file was described. More complex features are described below.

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

# Google Analytics

comic_git supports Google Analytics right out of the box! After you've signed up for [Google Analytics](https://analytics.google.com/) and generated the tracking ID for your webpage (looks like this: UA-123456789-0), you just need to add it to the `Tracking ID` option in the `[Google Analytics]` section of your `comic_info.ini` file.

Don't know what Google Analytics is or how to use it? [Google Analytics for Beginners](https://analytics.google.com/analytics/academy/course/6) has you covered!

# Transcripts

comic_git includes support for transcripts on every comic page! Just drop your transcript in the form of a *.txt file in your comic folder (except post.txt), and comic_git will load transcripts element on your comic page beneath your text post. Multiple languages are supported, with the filename of each *.txt file showing up as a separate item in the transcripts list. The transcripts list on the comic page is sorted alphabetically.

For example, if you want to add an English transcript to your comic, you simply need to make a file named `English.txt` in the comic folder that contains the transcript text, and it will show up on the comic page when your website is built.

Transcript files support [markdown](https://daringfireball.net/projects/markdown/syntax) and HTML syntax.

For more options, like disabling transcripts, changing the transcripts folder, and the default language, see the [Editing your Comic Info](Editing-your-Comic-Info#transcripts) page.

[← Uploading your Changes](Uploading-Your-Changes) | [Advanced Tips →](Advanced-Tips)