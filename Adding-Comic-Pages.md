[← Editing your Comic Info](Editing-your-Comic-Info) | [Customizing your Website →](Customizing-your-Website)

Uploading comic pages to your website is as simple as copying the comic image file to a folder and editing a text file!

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_your_comic/your_content_dir.png"></kbd><br>

Open the `comics` directory. When you created your own comic_git repository in [Getting Started](Getting-Started), you created a copy of the original repository. This includes some example comic pages to help you get started.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/comic_dir.png"></kbd><br>

The easiest way to upload a new comic page is to first make a copy of an existing directory in `your_content/comics`. After you've done that, you can delete the remaining example directories. 

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/new_dir.png"></kbd><br>

You can name the directory whatever you want, but be aware that it will show up in the URL for that page. E.g. **https://[username].github.io/[repo name]/comic/Page 1.html** 

Open the new directory you've created, and you should see a few files: `info.ini`, `post.txt`, and an image file.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/comic_files.png"></kbd><br>

# Comic File

First things first, delete the existing image file and copy whatever image file you want to use for your comic in its place. The name of your comic image file can be anything you want, even the same name as other comic image files in other folders.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/new_comic_file.png"></kbd><br>

# Page Info

Next, open `info.ini`. The file will look something like this:

```
Title = Page 197
Post date = November 27, 2019
Filename = Page_197.png
Alt text = Tamberlane, can you sign "ongoing trauma"?
Storyline = Chapter 4a
Characters = Avery, Belfry, Cur, Piper, Tamberlane
Tags = Tag 1, Tag 2, Tag 3
```

Edit the values in this file to match the comic you are uploading.

* Set `Title` to be the title of this particular comic page, as it will show up on your website page itself.
* Set `Post date` to be the date and/or time your comic is posted. This should match the format defined in your `comic_info.ini` file, as described in [Editing your Comic Info](Editing-your-Comic-Info). If you have not changed that option in your `comic_info.ini`, just use the same format already in the file. Note that if you set the Post date to sometime in the future, comic_git will not publish the page until that day comes around.
* Set `Filename` to be the filename of the comic image you just copied into this folder, without any of the directory path, but with the file extension.
* Set `Alt text` to be the text that should show up when the user hovers their mouse over the comic image. If you don't want alt text, you can leave this value blank.
* _Optional:_ Set `Storyline` to the name of the current chapter, book, section, or whatever else you use to separate out different parts of your webcomic. This is used when building the Archive page and Infinite Scroll page. If you delete this option or leave it blank, this page will just count as not having a storyline and won't show up on the Archive page.
* _Optional:_ Set `Characters` to be a comma-separated list of characters on this page. Any character names here will turn into a hyerlink which will will link to a list of pages with this character in them. You can delete or leave this option blank if you prefer.
* _Optional:_ `Tags` works exactly like `Characters` but shows up in a different list on the comic page, so you may keep lists of characters on a page separate from miscellaneous tags, if you prefer. 

When you're done, save and close `info.ini`.

> :information_source: **Scheduled Posts**
> 
> Any comic with a Post Date set in the future (according to the [Timezone](Editing-your-Comic-Info#timezone) you have set in your comic_info.ini file) will be "scheduled" for later, meaning it will not be published at that point in time. See the **Scheduled Posts** section below for more information.

# News Post

Open `post.txt` in a text editor like Notepad. The file will look something like this:

```
WHOOPS! Caught red-pawed! ...and poor Tamberlane is having a heck of a time today, isn’t she? 🙁

Thanks again to Chaon for letting me use Cur in his Patreon cameo!
```

This is the file where you put any text that accompanies your comic upload, like a few snarky comments, or perhaps a news post update. This file supports both [Markdown](https://daringfireball.net/projects/markdown/syntax) and HTML formatting including any CSS or Javascript you may want to add.

Note that all paragraphs must have two line breaks (e.g. a blank line) between them. Single line breaks will be ignored and converted into spaces.

You can even embed images in this page, like so:

```
Sorry, guys, I'm sick so no comic today. Please enjoy a sad panda instead.

<img src="your_content/images/sad_panda.png">
```

And you're done! You've now created your first comic page! If you like, you can [upload your changes now and see them on the web](Uploading-your-Changes). Or if you prefer, you can first spend some time [changing the colors, images, and other layout of your website](Customizing-your-Website).

Adding more pages in the future is just as easy as copying the comic folder, renaming it, and following the same steps as above. If you wish to edit a comic, swap out the image of an existing folder. If you wish to edit the post or page info of any comic, just edit `info.ini` or `post.txt`. If you wish to delete a comic, just delete the whole folder.

# Scheduled Posts

If you set the Post Date for a comic page for a future date or time (according to the [Timezone](Editing-your-Comic-Info#timezone) you have set in your comic_info.ini file), comic_git will not create that page when you push your changes to GitHub. However, the comic data (image file, info.ini file, etc.) are not gone, and the next time comic_git runs, that comic page may be created if it's no longer set for a future date.

By default, comic_git reruns every morning at 8:00 AM UTC to publish any comic posts that may have been scheduled previously. That is either 12am or 1am Pacific/West Coast (depending on Daylight Savings Time). If you wish to change this update schedule, you can do so by updating the following line in your `.github/workflows/main.yaml` file:

```
    - cron: '0 8 * * *'  # Runs at 8:00 AM UTC every day
```

The text `0 8 * * *` is what's called a "cron string" and it is a common way to tell computers when to perform automated tasks. This is a very powerful expression, but can be a little opaque. Fortunately, https://crontab.guru/ is an excellent resource for generating the correct cron string to represent whatever update schedule you want.

Note that the cron string is processed by GitHub assuming it's in UTC time. This means the update time changes with respect to most American timezones whenever Daylight Savings Time begins or ends. Unfortunately, there's no way to change this, so it's recommended that you either pick an update time in the middle of the night where your readers won't notice if the comic uploads one hour earlier for half of the year, or change the cron string whenever Daylight Savings Time changes.

[← Editing your Comic Info](Editing-your-Comic-Info) | [Customizing your Website →](Customizing-your-Website)