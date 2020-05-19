[← Learning the File Structure](Learning-the-File-Structure) | [Adding Comic Pages →](Adding-Comic-Pages)

> :information_source: **Quickstart Tip**
> 
> If you're setting up comic_git for the first time, and you just want to get started quickly without delving into all comic_git's features, you will only need to edit the [Comic Info] section.

When setting up your web comic, there are some important things you need to do to identify your comic, like give it a name or define what links go in the Links Bar. comic_git also supports a few extra features that can be enabled for your project, like automatically generating thumbnails for your comic pages. All these settings can be adjusted in the `your_content/comic_info.ini` file.

<kbd><img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/editing_your_website/comic_info.png"></kbd><br>

This file is a standard [INI file](https://en.wikipedia.org/wiki/INI_file) that you may have seen elsewhere, if you've ever edited config files for other programs. Its format is very simple: it consists of pairs of options and their values (e.g. `Title = Sample Comic`), and these options are separate into sections (e.g. `[Comic Info]`).

Each of the sections and their options are described in more detail below.

**Quick Links**

* [Comic Info](#comic-info)
  * [Comic name](#comic-name)
  * [Author](#author)
* [Comic Settings](#comic-settings)
  * [Delete scheduled posts](#delete-scheduled-posts)
  * [Date format](#date-format)
* [Pages](#pages)

## [Comic Info]

### Comic name

This is the name of your comic. The comic name shows up in the tab every time a page from your website is loaded. (e.g. Page 202 - Sample Comic). It does not have to match the name you gave your repository.

### Author

Whatever name or credit your wish to give for the creation of your comic. It can be a single name, a list of names, a sentence, whatever you want. _Note: Not currently in use._

## [Comic Settings]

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

## [Pages]

This is a special section without pre-defined options. This section tells comic_git what extra web pages beyond the standard comic pages to build. To the left of the equals sign is the template file name to use, to the right is the title of the page once it's built. For more info on modifying what pages load and how, see [Advanced Editing your Website](Advanced-Editing-your-Website).

# TBC

[← Learning the File Structure](Learning-the-File-Structure) | [Adding Comic Pages →](Adding-Comic-Pages)