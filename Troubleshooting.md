[← FAQ](FAQ) | [Home →](Home)

# Checking the Progress of Your Deployment

If your website doesn't update after you push a change, there's a chance something went wrong during the deployment to GitHub. There are a few things you should do:

## Check for Errors While Building Your Site

First, go to the **Actions** tab on the main page of your GitHub repo.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/troubleshooting/repo-actions.png">

Here, you will see all the times that GitHub attempted to build your website, each as an individual "Action". Successful Actions will have a green checkmark next to them. Actions that encountered an error will have a red X. If an Action is currently being performed, it will have a yellow, spinning circle.

To check the output logs of the most recent Action, click on its name. This will take you landing page for that particular Action.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/troubleshooting/actions-latest-build.png">

Then click on **build (3.8)** to view the logs for that Action.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/troubleshooting/actions-build-38.png">

Each GitHub Action is broken into many different steps, each of which can succeed or fail, as marked by the green checkmark or red X next to each one.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/troubleshooting/build-38-check-pipeline.png">

The most common step that breaks is the *Run python build script* step, and you can view the logs for that step by clicking on it. A failed step will have an error in it like this:

```
Traceback (most recent call last):
  File "src/scripts/build_site.py", line 440, in <module>
    main()
  File "src/scripts/build_site.py", line 419, in main
    "comic_title": comic_info.get("Comic Info", "Comic name"),
  File "/opt/hostedtoolcache/Python/3.8.3/x64/lib/python3.8/configparser.py", line 792, in get
    raise NoOptionError(option, section)
configparser.NoOptionError: No option 'Comic name' in section: 'Comic Info'
```

This is called a "Traceback" and it looks very intimidating, but the only part you should concern yourself with are the last two lines. This explains the error the script is running into, and hints at what you can do to fix it. I've provided a few common errors, their most common causes, and the recommended fix.

| Error | Description |
|-------|-------------|
| configparser.NoOptionError: No option '&lt;option&gt;' in section: '&lt;section&gt;' | This usually means you've accidentally deleted a line when updating your `comic_info.ini` file. Check the [Editing Your Comic Info](Editing-your-Comic-Info) page and make sure you have all the necessary options set. |
| KeyError: '&lt;key&gt;' | This is usually caused by the same issue as the above, though instead the missing option is in one of the `info.ini` files for a particular comic. Check the [Adding Comic Pages](Adding-Comic-Pages) page and make sure you have all the necessary options set. |
| ValueError: Not a boolean: &lt;value&gt; | In this case, you've set a value that should only be `True` or `False` to something else. Search your config files for the string shown in &lt;value&gt; in the given error, and fix that. |
| configparser.ParsingError: Source contains parsing errors: '&lt;text&gt;'<br>&nbsp;&nbsp;&nbsp;&nbsp;[line  #]: '&lt;text&gt;' | You've fat-fingered something in one of your config files, usually in the space between two config sections. Check your config files for any accidental changes. |
| ValueError: time data '&lt;date&gt;' does not match format '&lt;format string&gt;' | You've likely pushed a comic update with a Post date that doesn't match the `Date format` option in your comic_info.ini. Or, you made a change to the same option that doesn't match one of your comic's Post dates. Either fix the format string, or fix the Post date for the comic page that's having issues. |
| ValueError: unconverted data remains: &lt;text&gt; | Same as above. |
| FileNotFoundError: [Errno 2] No such file or directory: 'your_content/comics/&lt;page name&gt;/&lt;filename&gt;' | You've either provided an incorrect Filename in one of your `info.ini` files, or forgotten to copy the comic file into that folder. |

## Check if GitHub Pages Has Deployed

Every time you push a change to GitHub, a new deployment to GitHub Pages is created. Assuming your Action completed without errors (see previous subsection), if you still don't see the update on your website, it may be that the GitHub Pages deployment is just taking a while.

To check on the progress of your GitHub Pages deployment, go to the main page of your GitHub repo, and scroll down until you see the **Environments** section in the right sidebar. Click **github-pages**.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/troubleshooting/repo-environments.png">

Here you will see a list of all the times your repo has been deployed to GitHub Pages. If your website has just updated, the top deployment in the activity log should say "now" or "a few seconds ago" or "X minutes ago". If the top deployment is older than when you last pushed a change to your repo, give it a few more minutes. Sometimes it just takes a while.

<img src="https://raw.githubusercontent.com/ryanvilbrandt/comic_git/docs/docs/img/troubleshooting/deployments.png">

## Force Refresh your Browser

If you see a recent GitHub Pages deployment on this page but your website hasn't updated, it may be that your browser still has the old version cached, and you just need to force refresh your browser. The easiest way to do this is with Ctrl+F5. Otherwise, you may need to clear your browser's cache before refreshing the page.

Here are instructions on how to do that in [Firefox](https://support.mozilla.org/en-US/kb/how-clear-firefox-cache), [Chrome](https://support.google.com/accounts/answer/32050), [Internet Explorer](https://support.microsoft.com/en-us/help/17438/windows-internet-explorer-view-delete-browsing-history), and [Microsoft Edge](https://support.microsoft.com/en-us/help/10607/microsoft-edge-view-delete-browser-history).

# Check Your Published Branch

If you've doublechecked everything in the above section, verified that your website is building properly, and verified that the GitHub Pages deployment has completed, but you're still not seeing your website, it may be that you've published the wrong branch. It's especially likely this is what's happened if you're seeing comic_git's README file when you load your website rather than a webpage.

Go through the steps in [Publishing to GitHub Pages](Publishing-to-GitHub-Pages) and doublecheck that you're publishing to the `master` branch and not the `working` branch.

# Check Your Current Branch

Doublecheck that you are committing your changes to the `working` branch, not another branch like `master`, as described in [Uploading your Changes](Uploading-your-Changes).

[← FAQ](FAQ) | [Home →](Home)