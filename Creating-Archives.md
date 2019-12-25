_(Programmer's note: I'll be referencing my own GitHub Page for convenience while writing.)_

Good news! The archives are made automatically! Just go to https://ryanvilbrandt.github.io/comic_git/archive.html and you can see all the comic pages you created.

You just need to decide if you want your comics to show up as one big list, or split into different sections. If you want just one big list, you just need to delete all the text in the `/comics/archive_sections.txt` file.

If you want multiple sections, you need to fill the `/comics/archive_sections.txt` file with the sections you want, in the order you want them to appear. Then any comics with a tag matching that section will be loaded under that section in the archive page.

The most common use of this feature is to list your comics by Chapters. For example, you can put a list of chapters in the `/comics/archive_sections.txt` file like this:

```
Chapter 1
Chapter 2
Chapter 3
Chapter 4
```

And then the archive page will contain 4 sections, with the appropriate comic pages falling under their section.

**_WARNING_**: Make sure that a comic page only has one section in its tag list. Otherwise, it will show up in multiple sections. Also, if you decide to organize your archive by section, any pages without a matching section name in their tags will NOT show up in your archive list.

_(Programmer's Note: I may fix the above later. But assume this is the final functionality for now.)_