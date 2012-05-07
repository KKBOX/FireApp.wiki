Fire.app provides HTML template languages like ERB, Haml and Markdown.

**If you do not want to use them, you can ignore this section.**

## Why should I use HTML template languages like ERB or Haml?

1. You can use layout and partial.

    You can use layout and partial to control basic modules like header, footer, and navigation. Once you change the layout file, it applies across your whole site instantly.

2. You can use [[template helpers]].

3. You can use Ruby code like `10.times` to code faster.

## How to use ERB/Haml in Fire.app

### Page Template

If you name a file `PATH/TO/FILENAME.html.erb`, and open `http://127.0.0.1:24681/PATH/TO/FILENAME.html`, you will get compiled ERB output. If you name it `FILENAME.html.haml`, it will use Haml template engine.

### Layout

There are two ways to use layout:

1. put `_layout.html.erb` or `_layout.html.haml` in the folder (or the parent folder)
2. use specific layout file.

`_layout.html.erb` file may look like this:

    <!DOCTYPE html>
    <html>
        <head>
            <meta charset="utf-8">
            <title>Site Title</title>
            <link href="/stylesheets/style.css" rel="stylesheet">
        </head>
        <body>
            <div class="container">
                <div class="header"></div>
                <%= yield %>
                <div class="footer"></div>
            </div>
        </body>
    </html>

