Fire.app 的 Template Helpers 中提供了許多能產生假資料的 Lorem Ipsum Helpers，  
由於此類 helper 的名稱較長，若使用的編輯器為 Sublime Text 2 時可使用以下方法設定 Autocomplete 來加快開發速度。

1. 找到 Sublime Text 2 的 `Preferences` 選單，並點擊 `Browse Packages`，會開啟放置 Package 的資料夾 `Packages`。

2. 在 `Packages` > `User` 中新增一個檔案，檔名為 `erb.sublime-completions`。  
   內容如下：            
            

        {
          "scope": "text.html.ruby source.ruby.rails.embedded.html",
     
          "completions":
          [
            { "trigger": "lorem_image", "contents": "lorem_image('$1', :random_color => true)" },
            { "trigger": "lorem_email", "contents": "lorem_email" },
            { "trigger": "lorem_date", "contents": "lorem_date" },
     
            { "trigger": "lorem_name", "contents": "lorem_name" },
            { "trigger": "lorem_first_name", "contents": "lorem_first_name" },
            { "trigger": "lorem_last_name", "contents": "lorem_last_name" },
            { "trigger": "zh_lorem_name", "contents": "zh_lorem_name" },
            { "trigger": "zh_lorem_first_name", "contents": "zh_lorem_first_name" },
            { "trigger": "zh_lorem_last_name", "contents": "zh_lorem_last_name" },
         
            { "trigger": "lorem_paragraphs", "contents": "lorem_paragraphs $1 " },
            { "trigger": "lorem_sentences", "contents": "lorem_sentences $1 " },
            { "trigger": "lorem_words", "contents": "lorem_words $1 " },
            { "trigger": "zh_lorem_paragraphs", "contents": "zh_lorem_paragraphs $1 " },
            { "trigger": "zh_lorem_sentences", "contents": "zh_lorem_sentences $1 " },
            { "trigger": "zh_lorem_words", "contents": "zh_lorem_words $1 " },
     
            { "trigger": "limg", "contents": "lorem_image('$1', :random_color => true)" }
          ]
        }

3. 完成編輯後存檔並關閉，之後使用 `erb` 檔案時便可有 Lorem Ipsum Helpers Autocomplete 的效果。