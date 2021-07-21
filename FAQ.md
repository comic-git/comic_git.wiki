[← Advanced Tips](Advanced-Tips) | [Troubleshooting →](Troubleshooting)

* [I've installed GitHub Desktop. How do I use it to organize my comic files?](#ive-installed-github-desktop-how-do-i-use-it-to-organize-my-comic-files)
* [I pushed my comic update to GitHub, but it's not showing up on my GitHub Page.](#i-pushed-my-comic-update-to-github-but-its-not-showing-up-on-my-github-page)
* [How do I test my website before publishing it on GitHub Pages?](#how-do-i-test-my-website-before-publishing-it-on-github-pages)
* [How do I change my comic URL/my GitHub username/the name of my webcomic repository?](#how-do-i-change-my-comic-urlmy-github-usernamethe-name-of-my-webcomic-repository)
* [I'm reading through comic_git's template files trying to understand how it works, but these files are too confusing!](#im-reading-through-comic_gits-template-files-trying-to-understand-how-it-works-but-these-files-are-too-confusing)
* [I don't want my webcomic's home page to be the latest comic. How do I change that?](#i-dont-want-my-webcomics-home-page-to-be-the-latest-comic-how-do-i-change-that)
* [Are there any size/traffic limits on comic_git?](#are-there-any-sizetraffic-limits-on-comic_git)
* [Can I host smut/classy erotica/get-rich-quick scheme/something illegal with comic_git?](#can-i-host-smutclassy-eroticaget-rich-quick-schemesomething-illegal-with-comic_git)
* [I just realized that people can see pages before they are posted to my website by going to my GitHub repository! Can I make my GitHub repository private and still publish my website to GitHub Pages?](#i-just-realized-that-people-can-see-pages-before-they-are-posted-to-my-website-by-going-to-my-github-repository-can-i-make-my-github-repository-private-and-still-publish-my-website-to-github-pages)

# I've installed GitHub Desktop. How do I use it to organize my comic files?

GitHub Desktop is only used to publish your changes to GitHub, and thus to your website. All organization of your files will happen in the file browser on your PC (for Windows, that's File Explorer). However, comic_git makes this organization easy! Every comic page has its own folder, and every folder only needs a few files. See [Adding Comic Pages](Adding-Comic-Pages) for more information.

# I pushed my comic update to GitHub, but it's not showing up on my GitHub Page.

Your first step should be to [check for errors when building your website](Troubleshooting#Check-for-Errors-While-Building-Your-Site). Then, [check if your changes have been deployed to GitHub Pages yet](Troubleshooting#Check-if-GitHub-Pages-Has-Deployed). Finally, you may just need to [force refresh your browser](Troubleshooting#Force-Refresh-your-Browser) to see the changes.

# How do I test my website before publishing it on GitHub Pages?

The easiest way is to [build your website on your own computer](Advanced-Tips#building-your-website-on-your-own-pc). You can then [view that website on your own computer](Advanced-Tips#viewing-your-website-on-your-own-pc) as if it were a full webpage.

# How do I change my comic URL/my GitHub username/the name of my webcomic repository?

[Changing your Website URL](Advanced-Tips#changing-your-website-url) has you covered.

# I'm reading through comic_git's template files trying to understand how it works, but these files are too confusing!

The templates in `src/templates/` make use of a somewhat advanced feature of Jinja2 that lets them "extend" the base.tpl template. This makes it easier for me to manage and update these files for core comic_git, but can make them difficult for Jinja2 novices to understand and edit if they want to make more complicated changes to their website than the base comic_git functions allow.

I've included a simplified version of the comic.tpl file at `src/extras/comic_minimal.tpl` for anyone who wants to edit their comic page and start from a cleaner slate. This same file can also be used to create other custom pages by replacing everything in the `container` div and writing either plain HTML or your own Jinja2 template. Though if you do that, I request that you please keep the `powered-by` div at the bottom so people know how to make their own cool web comics just like you did. 😃

# I don't want my webcomic's home page to be the latest comic. How do I change that?

I've created a sample, very simple landing page at `src/extras/index_home_page.tpl`. To use this page instead of your latest comic page as your website's home page, delete the existing `index.tpl` file in the `src/templates/` directory, copy `src/extras/index_home_page.tpl` into the `src/templates/` directory, and rename it to `index.tpl`. This file is very straightforward (compared to the rest of comic_git's template files) and should hopefully be enough to get you started with making your own custom home page!

# Are there any size/traffic limits on comic_git?

comic_git itself is highly performant. For a small webcomic, it will build the whole site in less than a second. For a major webcomic with over 200 pages, its build time has been known to range from 1 second to 10 seconds, depending on computer load at the time. In terms of serving the website, that is entirely reliant on the abilities of the web server comic_git is hosted on.

However, GitHub Pages has [limits](https://docs.github.com/en/github/working-with-github-pages/about-github-pages#usage-limits) on how big and how popular your website can get. It's recommended you read their terms of use, but in short your website should stay under 1 GB in size, and shouldn't serve  more than 100 GB of data per month. If you go over those limits, my experience shows that GitHub will not bring down the hammer on you right away, but they may eventually reach out to you to discuss the situation. In the worst case, they will reserve the right to close down your repository. If that happens, fear not, because [there are other options](Advanced-Tips#hosting-comic_git-outside-of-github-pages) for how to host comic_git.

# Can I host smut/classy erotica/get-rich-quick scheme/something illegal with comic_git?

I cannot stop you from publishing any content you want with comic_git. Whatever you do with my software is your own choice, and I promise no liability or responsibility on my part for your actions while using it.

GitHub Pages' terms of use are a little more restrictive, however. [Their documentation goes into more detail here](https://docs.github.com/en/github/working-with-github-pages/about-github-pages#prohibited-uses), but porn, commercial websites, and illegal content are prohibited. If your website falls under any of those categories, you can still use comic_git [with another hosting service](Advanced-Tips#hosting-comic_git-outside-of-github-pages).

# I just realized that people can see pages before they are posted to my website by going to my GitHub repository! Can I make my GitHub repository private and still publish my website to GitHub Pages?

You absolutely can! However, publishing a private GitHub repo is not an option available on a free GitHub account. To do this, you will need to update your account to a [GitHub Pro](https://github.com/account/upgrade) account. This only costs $4 per month, and if you compare this to equivalent services you'd be using otherwise, like Squarespace at $12 per month, it's very affordable. 

Follow [these instructions](Advanced-Tips#switching-from-a-public-to-a-private-repo) to switch your repository from Public to Private. You can even [use a hosting service other than GitHub Pages](Advanced-Tips#hosting-comic_git-outside-of-github-pages) if you prefer, to avoid having to upgrade to GitHub Pro.

[← Advanced Tips](Advanced-Tips) | [Troubleshooting →](Troubleshooting)