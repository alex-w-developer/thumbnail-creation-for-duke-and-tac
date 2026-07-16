1. Get program open and open the dev tools (go to network tab)
2. Save program, you will see a updateProgram thing pop up on the network tab
3. Press “Copy as fetch”
4. Paste what you just copied into a google docs
5. Find an image you would like to use as the thumbnail, it must be a png file
6. Go to base64.guru/converter/encode/image/png
7. Select “Data URI…” in the output format section
8. Encode the png to base64
9. Copy the output
10. Go back to your google docs
11. Find the region in the pasted text that says “data:image/png;base64,....”
12. Double click and highlight from “data:image” to “=”
13. Paste your base64 encoded png
14. Copy the entire modified fetch
15. Paste in console
16. Go to your profile page and see changes

If you get an error after doing step 15, and it says something like syntax error, it’s likely due to invisible, non-breaking space characters (that’s what happened to me). You can just paste the error and the fetch into Gemini and have it give you the non broken spaced out version.

**Important: Khan Academy typically expects program thumbnails to be 200x200 pixels. So get the right png size (a 200x200 pixel png)
