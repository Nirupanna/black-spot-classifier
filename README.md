# Black Spot Classifier

A browser-based app that checks a photo of a roadside spot for dumped garbage
and ranks which spots should be cleared first. Built as a student project for
the garbage "black spots" problem around Jain Global Campus.

**Live demo:** https://nirupanna.github.io/black-spot-classifier/

## How it works
1. Add at least 3 photos of garbage spots and 3 of clean spots.
2. Enter a place name, choose what is nearby and upload a photo.
3. The photo is shrunk to 64 × 64 pixels and described by 14 numbers
   (12 colour proportions and 2 edge measures).
4. The 3 most similar examples vote (k-nearest neighbours), and closer
   examples count for more.
5. Garbage spots are scored and listed, highest first.

## Priority score
score = 3 × frequency + 2 × size + 4 × risk

- **Frequency:** reports of the same place (1 to 3)
- **Size:** estimated from clutter in the photo (1 to 3)
- **Risk:** based on what is nearby (1 to 3)

## Privacy
Photos are processed in your browser and are not uploaded.
Please avoid photos with people in them.

## Limitations
- Shadows, leaves or patterned floors can cause wrong results.
- Examples and reports are lost when the page is refreshed.

## Built with
HTML, CSS and JavaScript (Canvas API), hosted on GitHub Pages.

## Team (Group 4)
- Nirupanna Debnath
- Pranavi Priya
- Ranjitha
