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
   - the nav in `index.html`, `404.html`, and each article
   - the homepage list under "Notes from a small dog"
   - `sitemap.xml`
4. Link the new page from at least one related article.

Write in Milo's voice if you want, and keep facts about Milo limited to things you are happy to publish. General Chihuahua information is fine. Do not present it as medical advice.

## Google Search Console

After this update is live:

1. Open [Google Search Console](https://search.google.com/search-console).
2. Add a property for `https://milo-the-dog.amitgrinson.com/`.
3. Verify ownership. DNS verification on the domain is the simplest option. If you prefer an HTML tag, paste the `google-site-verification` meta tag into the `<head>` of `index.html` and push.
4. Submit `https://milo-the-dog.amitgrinson.com/sitemap.xml`.

Placeholder: if you send a Search Console HTML tag later, it can go here in `index.html`:

```html
<!-- <meta name="google-site-verification" content="PASTE_TOKEN_HERE"> -->
```

## Owner notes

- The homepage still says Milo is "~7 years old". That line was written around 2021. Update it when you want the public age to be current.
- `img/2.jpg` previously contained GPS metadata from the camera. The published file has been recompressed and that metadata removed.
