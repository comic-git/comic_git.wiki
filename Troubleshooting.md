# FAQ

## I pushed my comic update to GitHub, but it's not showing up on my GitHub Page.

Your first step should be to [check for errors when building your website]().

# Checking the Progress of Your Deployment

If your website doesn't update after you push a change, there's a chance something went wrong during the deployment to GitHub. There are a few things you should do:

## Checking for Errors While Building Your Site

First, go to the [Actions] tab on the main page of your GitHub repo.

[]

Here, you will see all the times that GitHub attempted to build your website, each as an individual "Action". Successful Actions will have a green checkmark next to them. Actions that encountered an error will have a red X. If an Action is currently being performed, it will have a yellow, spinning circle.

To check the output logs of the most recent Action, click on its name. This will take you landing page for that particular Action.

[]

Then click on *build (3.8)* to view the logs for that Action.

[]

Each GitHub Action is broken into many different steps, each of which can succeed or fail, as marked by the green checkmark or red X next to each one. The most common step that breaks is the *Run python build script* step, and you can view the logs for that step by clicking on it. A failed step will have an error in it like this:

```
Traceback here
```

This is called a "Traceback" and it looks very intimidating, but the only part you should concern yourself with are the last two lines. This explains the error the script is running into, and hints at what you can do to fix it. I've provided a few common errors, their most common causes, and the recommended fix.

| Error | Description |
|-------|-------------|
| configparser.NoOptionError: No option '&lt;option&gt;' in section: '&lt;section&gt;' | This usually means you've accidentally deleted a line when updating your `comic_info.ini` file. Check the [Editing Your Comic Info](Editing-your-Comic-Info) page and make sure you have all the necessary options set. |
| KeyError: '&lt;key&gt;' | This is usually caused by the same issue as the above, though instead the missing option is in one of the `info.ini` files for a particular comic. Check the [Adding Comic Pages](Adding-Comic-Pages) page and make sure you have all the necessary options set. |
| ValueError: Not a boolean: &lt;value&gt; | In this case, you've set a value that should only be `True` or `False` to something else. Search your config files for the string shown in &lt;value&gt; in the given error, and fix that. |
| configparser.ParsingError: Source contains parsing errors: '&lt;text&gt;'<br>    [line  #]: '&lt;text&gt;' | You've fat-fingered something in one of your config files, usually in the space between two config sections. Check your config files for any accidental changes. |
| ValueError: time data '&lt;date&gt;' does not match format '&lt;format string&gt;' | You've likely pushed a comic update with a Post date that doesn't match the `Date format` option in your comic_info.ini. Or, you made a change to the same option that doesn't match one of your comic's Post dates. Either fix the format string, or fix the Post date for the comic page that's having issues. |
| ValueError: unconverted data remains: &lt;text&gt; | Same as above. |
| FileNotFoundError: [Errno 2] No such file or directory: 'your_content/comics/&lt;page name&gt;/&lt;filename&gt;' | You've either provided an incorrect Filename in one of your `info.ini` files, or forgotten to copy the comic file into that folder. |
