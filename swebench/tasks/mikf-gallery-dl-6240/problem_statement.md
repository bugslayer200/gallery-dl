# Add support for rule34vault.com

## Description

gallery-dl currently has no support for [rule34vault.com](https://rule34vault.com/), an adult image-sharing booru site. Users who want to download images and videos from this site have no way to do so with gallery-dl.

## Expected Behavior

A new extractor module should be added for `rule34vault.com` that supports three types of URLs:

- **Tag/search pages**: `https://rule34vault.com/<tag>` — Download all media matching a given tag search.
- **Individual posts**: `https://rule34vault.com/post/<id>` — Download the image or video from a single post.
- **Playlists**: `https://rule34vault.com/playlists/view/<id>` — Download all media from a given playlist.

Media files are served from the CDN at `r34xyz.b-cdn.net`, with URLs structured as:
`https://r34xyz.b-cdn.net/posts/<3-digit prefix>/<full id>/<full id>.(jpg|mp4)`

where `<3-digit prefix>` is the first three digits of the post ID.

## Details

- Downloading from `https://rule34vault.com/sfw` (a tag search) should retrieve media whose URLs match `https://r34xyz.b-cdn.net/posts/<digits>/<digits>/<digits>.(jpg|mp4)`.
- Downloading post `https://rule34vault.com/post/486545` should yield `https://r34xyz.b-cdn.net/posts/486/486545/486545.jpg`.
- Downloading post `https://rule34vault.com/post/382937` (a video) should yield `https://r34xyz.b-cdn.net/posts/382/382937/382937.mp4`.
- Downloading playlist `https://rule34vault.com/playlists/view/20164` should retrieve all 55 items.

## Why This Matters

This is a popular booru-style site with a large library of images and videos. Supporting it brings gallery-dl in line with similar booru extractors already in the project. The extractor's URL patterns must not conflict with any other registered extractor.
