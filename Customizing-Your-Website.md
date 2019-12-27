# Name Your Website

If you've been going through these help files in order, you may have noticed that while you have a working website with a comic page of your very own, it still has the wrong title. You can give it the proper title by opening up `your_content/comic_info.json` in a text editor. It will look something like below:

```
{
  "name": "Example Comic",
  "author": "Person McSample"
}
```

Update `name` to the comic name you want to use. This will show up in the title bar of all your web pages from now on. For example, when browsing through your comic pages, the title bar will say "<name of comic page> - <name of comic>".

# Create a Banner Image

The first thing your users see when they come to your website is the banner at the top of the screen. You should probably make one of your own. When you do, save it as a PNG, name it "banner.png", and copy it into the `your_content/images/` folder. That filename is case-sensitive, so make sure you name it exactly that.

This `images` folder is for your own personal use. It's recommended that you put any images here that you want to use in other parts of your website, like a cast page or your text posts.

# Customizing Archives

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