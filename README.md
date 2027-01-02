# Milo the dog

A personal website for Milo, a Chihuahua living in Rehovot, Israel.

Live site: [https://milo-the-dog.amitgrinson.com](https://milo-the-dog.amitgrinson.com)

The site is plain HTML and CSS. Netlify can publish the repository as-is. There is no build step.

## Add a new photo to the homepage

1. Put the image in `img/`. Use a short filename such as `4.jpg`.
2. Resize it so the long side is about 1600 pixels, and export a JPEG. Phone originals are often several megabytes and slow the page down.
3. Open `index.html` and copy one `<div class="image">...</div>` block inside `.photo-container`.
4. Update the `src`, `width`, `height`, `alt` text, and the caption in `.image__description`.
5. Commit and push. Netlify will redeploy.

Keep alt text descriptive, for example: `Milo sitting in a sunny window`. Do not add photos of children.

## Add a new note or article

1. Copy an existing article, such as `chihuahua-daily-routine.html`, to a new filename.
2. Change the `<title>`, meta description, canonical URL, Open Graph tags, heading, and body.
3. Add the new page to:
   - `articles.html`, in the matching section
   - the homepage list under "Notes from a small dog"
   - `sitemap.xml`
4. Link the new page from at least one related article.

The sitewide menu is only Home, Articles, and About Milo. Do not add each new post to the nav.

Write in Milo's voice if you want, and keep facts about Milo limited to things you are happy to publish. General Chihuahua information is fine. Do not present it as medical advice.

## Google Search Console

The homepage is verified with a Google Search Console HTML tag in the `<head>` of `index.html`.

1. Open [Google Search Console](https://search.google.com/search-console).
2. Confirm the property `https://milo-the-dog.amitgrinson.com/` is verified via the HTML tag.
3. Submit `https://milo-the-dog.amitgrinson.com/sitemap.xml`.

## Owner notes

- Milo was born on July 14, 2016. The homepage says that, and a small script adds his current age when JavaScript is available.
- `img/2.jpg` previously contained GPS metadata from the camera. The published file has been recompressed and that metadata removed.
