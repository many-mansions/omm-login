# omm-login

The right side of our login page: a plain background, one help link and one decorative strip. It has no scripts or forms. People see it next to where they sign in, so be careful with any change.

Keep only this page in here. Never add client information, login details, names, phone numbers or files from other projects. Anyone can open this page, so link only to sites that ask people to sign in.

## Change the link

1. Open `index.html` and choose the pencil to edit it.
2. Near the bottom, change the address inside `href="..."` or the words after it. Keep `target="_blank"`, because the help site won't open inside the login page.
3. Choose **Commit changes**.
4. Wait about 10 minutes, then reload the page.

## Swap the art

1. Name the new image `strip.svg`. It repeats down the right edge, so make it tall and narrow, with a top and bottom that meet well.
2. Choose **Add file > Upload files**, add the image, and choose **Commit changes**.

To change its width, edit the number in `--strip-width: 20px;` in `index.html`. The background color is `#f4f6f9`.
