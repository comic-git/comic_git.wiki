[← Learning the File Structure](Learning-the-File-Structure) | [Adding Comic Pages →](Adding-Comic-Pages)

> :information_source: **Quickstart Tip**
> 
> If you're setting up comic_git for the first time, and you just want to get started quickly without delving into all comic_git's features, you will only need to edit the [Comic Info] section.

When setting up your web comic, there are some important things you need to do to identify your comic, like give it a name or define what links go in the Links Bar. comic_git also supports a few extra features that can be enabled for your project, like automatically generating thumbnails for your comic pages. All these settings can be adjusted in the `your_content/comic_info.ini` file.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/editing_your_website/comic_info.png"></kbd><br>

This file is a standard [INI file](https://en.wikipedia.org/wiki/INI_file) that you may have seen elsewhere, if you've ever edited config files for other programs. Its format is very simple: it consists of pairs of options and their values (e.g. Title = Sample Comic), and these options are separate into sections (e.g. [Comic Info]).

Each of the sections and their options are described in more detail below.

**Quick Links**

* [Comic Info](#comic-info)
  * [Comic name](#comic-name)
  * [Author](#author)

## [Comic Info]

### Comic name

This is the name of your comic. The comic name shows up in the tab every time a page from your website is loaded. (e.g. Page 202 - Sample Comic). It does not have to match the name you gave your repository.

### Author

Whatever name or credit your wish to give for the creation of your comic. It can be a single name, a list of names, a sentence, whatever you want. _Note: Not currently in use._

## Comic Settings

### Delete scheduled posts

When comic_git encounters a comic with a Post Date set in the future, it will not generate an HTML file for that particular comic. However, if someone understands the layout of comic_git and can guess the pattern you use for naming your comic pages, they can navigate to and pull down things like your comic image file and the meta data that goes with it (e.g., alt text, text post) before the comic is supposed to go live.

If you set **Delete scheduled posts** to True, comic_git will delete the folder for all scheduled posts before it publishes to GitHub Pages. This will NOT delete the folder in the **working** branch, so you're not at risk of losing any work through normal use of comic_git.

This value defaults to False, because it is possible to run the script that builds your website on your local machine (see [Generating your Website Yourself](Generating-your-Website-Yourself)), which increases the risk of irretrievably losing data if this option isn't changed before building locally.

### Date format

This is the date format that all your comic Post dates will be in. By default, they're similar to `July 20, 1969`. It's necessary that all Post dates use the same format, so that comic_git knows how to organize your posts chronologically.

The following table is a list of common date format strings. You can copy/paste any of these into the **Date format** option to change what date format to use in your comic files. (See [Adding Comic Pages](Adding-Comic-Pages)) for more info on setting the Post dates for your comics)

| Format string         | Example                   |
| --------------------- | ------------------------- |
| %B %d, %Y             | July 16, 1969             |
| %Y-%m-%d              | 1969-07-16                |
| %a, %d %b %Y %H:%M:%S | Wed, 16 Jul 1969 04:20:00 |

You can also build your own format strings. See https://docs.python.org/3/library/time.html#time.strftime for the list of %-substitutions you can use.

## Pages

This is a special section without pre-defined options. This section tells comic_git what extra web pages beyond the standard comic pages to build. To the left of the equals sign is the template file name to use, to the right is the title of the page once it's built. For more info on modifying what pages load and how, see [Advanced Editing your Website](Advanced-Editing-your-Website).

**TBC**

------

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_your_comic/your_content_dir.png"></kbd><br>

The **comics** directory is where you will put your comic pages. This is described more in [Adding Comic Pages](Adding-Comic-Pages).

The **colors_and_layouts** and **images** folders are described in [Customizing your Webcomic](Customizing-your-Webcomic).

For now, open the **comic_info.ini** file.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_your_comic/editing_comic_info1.png"></kbd><br>

This file contains all the information and settings that define your webcomic as a whole. This is described more in [Editing your Comic Info](Editing-your-Comic-Info).

For now, edit the Title and Author to match your comic. Save the file and close it. Note: currently the Author setting doesn't have any effect.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_your_comic/editing_comic_info2.png"></kbd><br>

Open the `comics` directory. When you created your own comic_git repository in [Getting Started](Getting-Started), you created a copy of the original repository. This includes some example comic pages to help you get started.

![](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_comic_pages/comics_dir.png)

# Create a New Comic Folder

The easiest way to upload a new comic page is to first make a copy of an existing directory in `your_content/comics`. After you've done that, you can delete the remaining example directories.

![](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_comic_pages/new_dir.png)

<details>
<summary><strong>Important Note About Comic Folder Names<strong></summary>

> In a later step, you will use a batch script to create a directory list of all your comic pages. On Windows, batch scripts are not very smart about how files are sorted, so if you have files named "1" through "10", Windows will sort them like "1, 10, 2, 3...". To make sure your folders stay in the correct order, it's recommended that you number them with leading zeroes, like 001, 002, 003.
> 
> Note that you do not have to only use numbers. You can choose any name for your folders you like that Windows will accept, just be aware of how Windows will sort your folders. It can be useful to start your folder names with numbers with leading zeroes and a more readable name after it. For example, "001 - My First Page", "002 - Meet the Villain".

</div>
</details>

Open the new directory you've created, and you should see a few files: `info.json`, `post.html`, and an image file.

![](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_comic_pages/comic_files.png)

# Copy your Comic File

First things first, delete the existing image file and copy whatever image file you want to use for your comic in its place. Unlike your comic folder name, the name of your comic image file can be anything you want, even the same name as other comic image files in other folders.

![](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_comic_pages/new_comic_file.png)

# Edit the Comic Data

## Comic Data

Open the `info.json` file in a text editor like Notepad. **Careful:** Double-clicking will likely try to open the file in a web browser or something else.

The file will look something like this:

```
{
  "title": "Page 197",
  "post_date": "November 27, 2019",
  "filename": "Page_197.png",
  "alt_text": "Tamberlane, can you sign \"ongoing trauma\"?",
  "tags": ["Chapter 4 (section 1)", "Avery", "Belfry", "Cur", "Piper", "Tamberlane"]
}
```

Edit the values in this file to match the comic you are uploading, making sure to put every value in quotation marks. Note that if you want to put double-quotes in any of the values themselves, you will need to escape the quote like this: `\"`

* Set `title` to be the title of this particular comic page, as it will show up on your website page itself.
* Set `post_date` to be the date and/or time your comic is posted. This can be any format you like, but it's recommended that you use a similar datetime format across your whole website. **Note:** comic_git will **NOT** delay posting comics for you. This date is purely for display on the website. You are responsible for posting comic pages only when they're ready for the public to view them.
* Set `filename` to be the filename of the comic image you just copied into this folder, without any of the directory path, but with the file extension.
* Set `alt_text` to be the text that should show up when the user hovers their mouse over the comic image. If you don't want alt text, just leave this value as `""`
* Set `tags` to be a list of all the tags on your comic, like in the example above. These tags can be any values you want. It's recommended to give each page a chapter tag, as this will be used by the `archive.html` page later. Character names in tags is also recommended.

When you're done, save and close `info.json`.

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

# Rebuild the Directory List

Once you have all the info for your new comic page updated, the last step is to update the directory list. Do this by going to the `your_content` folder and finding the `rebuild_directory_list.bat` file.

![](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_comic_pages/rebuild_directory_list.png)

This is a batch script. Running this will update the `directory_list.txt` file to be a list of all the folders in your `comics` folder, sorted by name. To run this batch script, just double-click it. You should see a black Command Prompt window pop up for half a second, then go away. Once that's done, open the `directory_list.txt` file to verify it matches the folders in your `comics` folder.

![](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/uploading_comic_pages/directory_list.png)

# Upload your Comic to GitHub

The last step is to upload your comic to GitHub! Remember that we set up your account in GitHub and GitHub Desktop on the [Getting Started page](https://github.com/ryanvilbrandt/comic_git/wiki/Getting-Started). Open GitHub Desktop.

You should notice that the main screen looks a little different now that you've added your comic pages and accompanying text. The left column on GitHub Desktop displays which files have been added, changed, or deleted on the left side.

![Changes made](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/gitcomic13-changes.jpeg)

You can choose to discard any changes you didn't intend by right-clicking the change and clicking **Discard changes...**

Type the name of the update in the lower left. As this will be for a regular comic, you may wish to title the update something like "Dec 24 19 Page" or something similar. The name of the update is not used in any code, but will aid you in keeping your comic organized.

Once titled, you may add a description if you like (but is not required).

When you are satisfied, click **Commit to master**. This packages the entire update as a "commit".

![Commit to master](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/gitcomic14-commit.jpeg)

Click **Push origin**. This is the action that actually sends your files and changes to GitHub.

![Push origin](https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/gitcomic15-push.jpeg)

Once this is complete, your website should now be updated! Go to **https://[your-username].github.io/[your-comic]/** to view the new pages. If you see something that needs tweaking, just follow these same steps to push a new commit to GitHub.