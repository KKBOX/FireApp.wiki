# Template Helpers

You can create a file named `view_helpers.rb`. The idea is borrowed from [Serve](http://get-serve.com/) and [Middleman](http://middlemanapp.com/).

There are some built-in helpers:

* html_escape, h
* json_escape, j
* content_for
* link_to, mail_to
* javascript_include_tag, stylesheet_link_tag
* livereload_js: insert liverload-js code

Fire.app also comes with some helpers to make fake text/images. The idea is borrowed from [Frank](https://github.com/blahed/frank) and [Middleman](http://middlemanapp.com/).

* lorem_word, lorem_words
* lorem_sentence, lorem_sentences
* lorem_paragraph, lorem_paragraphs
* lorem_date
* lorem_name
* lorem_first_name
* lorem_last_name
* lorem_email
* lorem_image

And some helpers for Chinese (because we use Chinese):

* zh_lorem_word, zh_lorem_words
* zh_lorem_sentence, zh_lorem_sentences
* zh_lorem_paragraph, zh_lorem_paragraphs
* zh_lorem_name
* zh_lorem_name_pinyin
* zh_lorem_first_name
* zh_lorem_first_name_pinyin
* zh_lorem_last_name
* zh_lorem_last_name_pinyin
* zh_lorem_email