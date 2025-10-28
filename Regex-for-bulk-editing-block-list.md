Blocking with the context menu can be done quickly to block dozens of channels in only a few moments. The output in the file contains unnecessary information. See below.

// Blocked by context menu (DR-Stories) (10/27/2025, 9:41:10 PM)
UC8BgBXEg-p3FgOIDIxQP7Rg

For now the formatting should be:

// DR-Stories
UC8BgBXEg-p3FgOIDIxQP7Rg

Use find and replace to replace " Blocked by context menu (" to delete the text before the channel name. To delete the text after, use the following regex.

(this regex may need to be modified to account for the extra digits if the time is 1:50 vs 10:50)
\S \S\d\d\S\d\d\S\d\d\d\d\S \d\S\W\d\d\W\d\d \w\w\S

This will allow you to bulk edit all the blocked channels in two actions.