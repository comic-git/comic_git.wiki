# I've installed GitHub Desktop. How do I use it to organize my comic files?

GitHub Desktop is only used to publish your changes to GitHub, and thus to your website. All organization of your files will happen in the file browser on your PC (for Windows, that's File Explorer). However, comic_git makes this organization easy! Every comic page has its own folder, and every folder only needs a few files. See [Adding Comic Pages](Adding-Comic-Pages) for more information.

# I pushed my comic update to GitHub, but it's not showing up on my GitHub Page.

Your first step should be to [check for errors when building your website](#Check-for-Errors-While-Building-Your-Site). Then, [check if your changes have been deployed to GitHub Pages yet](#Check-if-GitHub-Pages-Has-Deployed). Finally, you may just need to [force refresh your browser](#Force-Refresh-your-Browser) to see the changes.

# How do I test my website before publishing it on GitHub Pages?

The easiest way is to [build your website on your own computer](Advanced-Tips#building-your-website-on-your-own-pc). You can then [view that website on your own computer](Advanced-Tips#viewing-your-website-on-your-own-pc) as if it were a full webpage.

# How do I change my comic URL/my GitHub username/the name of my webcomic repository?

[Changing your Website URL](Advanced-Tips#changing-your-website-url) has you covered.

# Are there any size/traffic limits on comic_git?

comic_git itself is highly performant. For a small webcomic, it will build the whole site in less than a second. For a major webcomic with over 200 pages, its build time has been known to range from 1 second to 10 seconds, depending on computer load at the time. In terms of serving the website, that is entirely reliant on the abilities of the web server comic_git is hosted on.

However, GitHub Pages has [limits](https://docs.github.com/en/github/working-with-github-pages/about-github-pages#usage-limits) on how big and how popular your website can get. It's recommended you read their terms of use, but in short your website should stay under 1 GB in size, and shouldn't serve  more than 100 GB of data per month. If you go over those limits, my experience shows that GitHub will not bring down the hammer on you right away, but they may eventually reach out to you to discuss the situation. In the worst case, they will reserve the right to close down your repository. If that happens, fear not, because [there are other options](Advanced-Tips#hosting-comic_git-outside-of-github-pages) for how to host comic_git.

# Can I host smut/classy erotica/get-rich-quick scheme/something illegal with comic_git?

I cannot stop you from publishing any content you want with comic_git. Whatever you do with my software is your own choice, and I promise no liability or responsibility on my part for your actions while using it.

GitHub Pages' terms of use are a little more restrictive, however. [Their documentation goes into more detail here](https://docs.github.com/en/github/working-with-github-pages/about-github-pages#prohibited-uses), but porn, commercial websites, and illegal content are prohibited. If your website falls under any of those categories, you can still use comic_git [with another hosting service](Advanced-Tips#hosting-comic_git-outside-of-github-pages).