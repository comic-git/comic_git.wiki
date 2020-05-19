[← Editing your Comic Info](Editing-your-Comic-Info) | [Customizing your Website →](Customizing-your-Website)

Uploading comic pages to your website is as simple as copying the comic image file to a folder and editing a text file!

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_your_comic/your_content_dir.png"></kbd><br>

Open the `comics` directory. When you created your own comic_git repository in [Getting Started](Getting-Started), you created a copy of the original repository. This includes some example comic pages to help you get started.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/comic_dir.png"></kbd><br>

The easiest way to upload a new comic page is to first make a copy of an existing directory in `your_content/comics`. After you've done that, you can delete the remaining example directories.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/new_dir.png"></kbd><br>

<details>
<summary><strong>Important Note About Comic Folder Names<strong></summary>

> In a later step, you will use a batch script to create a directory list of all your comic pages. On Windows, batch scripts are not very smart about how files are sorted, so if you have files named "1" through "10", Windows will sort them like "1, 10, 2, 3...". To make sure your folders stay in the correct order, it's recommended that you number them with leading zeroes, like 001, 002, 003.
> 
> Note that you do not have to only use numbers. You can choose any name for your folders you like that Windows will accept, just be aware of how Windows will sort your folders. It can be useful to start your folder names with numbers with leading zeroes and a more readable name after it. For example, "001 - My First Page", "002 - Meet the Villain".

</div>
</details>

Open the new directory you've created, and you should see a few files: `info.ini`, `post.html`, and an image file.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/comic_files.png"></kbd><br>

# Copy your Comic File

First things first, delete the existing image file and copy whatever image file you want to use for your comic in its place. The name of your comic image file can be anything you want, even the same name as other comic image files in other folders.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/adding_comic_pages/new_comic_file.png"></kbd><br>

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
* Set `Post date` to be the date and/or time your comic is posted. This should match the format defined in your `comic_info.ini` file, as described in [Editing your Comic Info](Editing-your-Comic-Info). If you have not changed that option in your `comic_info.ini`, just use the same format already in the file.
* Set `Filename` to be the filename of the comic image you just copied into this folder, without any of the directory path, but with the file extension.
* Set `Alt text` to be the text that should show up when the user hovers their mouse over the comic image. If you don't want alt text, you can leave this value blank.
* _Optional:_ Set `Storyline` to the name of the current chapter, book, section, or whatever else you use to separate out different parts of your webcomic. This is used when building the Archive page and Infinite Scroll page. If you delete this option or leave it blank, this page will just count as not having a storyline and won't show up on the Archive page.
* _Optional:_ Set `Characters` to be a list of characters on this page. Any character names here will turn into a hyerlink which will will link to a list of pages with this character in them. You can delete or leave this option blank if you prefer.
* _Optional:_ `Tags` works exactly like `Characters` but shows up in a different list on the comic page, so you may keep lists of characters on a page separate from miscellaneous tags, if you prefer. 

When you're done, save and close `info.ini`.

## Text Post

Open `post.html` in a text editor like Notepad. **Careful:** Double-clicking will likely try to open the file in a web browser or something else.

The file will look something like this:

```
<p>WHOOPS! Caught red-pawed! ...and poor Tamberlane is having a heck of a time today, isn’t she? 🙁</p>

<p>Thanks again to Chaon for letting me use Cur in his Patreon cameo!</p>
```

This is the file where you put any text that accompanies your comic upload, like a few snarky comments, or perhaps a news post update. Note that this is an HTML file, so it supports any HTML tags, CSS, or Javascript you may want to add.

If you're adding a single sentence, you don't need to include any HTML tags. However, multiple paragraphs won't register unless you put each paragraph in its own set of `<p> ... </p>` tags.

You can even embed images in this page, like so:

```
<p>Sorry, guys, I'm sick so no comic today. Please enjoy a sad panda instead.</p>

<p><img src="your_content/images/sad_panda.png"></p>
```

And you're done! You've now created your first comic page! If you like, you can [upload your changes now and see them on the web](Uploading-your-Changes). Or if you prefer, you can first spend some time [changing the colors, fonts, and other layout of your website](Customizing-your-Website).

[← Editing your Comic Info](Editing-your-Comic-Info) | [Customizing your Website →](Customizing-your-Website)