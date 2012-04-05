Fire.app provides HTML template languages like ERB, Haml and Markdown.

**If you do not want to use them, you can ignore this section.**

# Why should I use HTML template languages like ERB or Haml?

1. You can use layout and partial.

    You can use layout and partial to control basic modules like header, footer, and navigation. Once you change the layout file, it applies across your whole site instantly.

2. You can use [helpers][template headers].

3. You can use Ruby code.

    You can use ruby code to make prototype faster. For example, if you want a `<ul>` list with 10 `li`s:

    <ul>
        <% 10.times do |x| %>
        <li><%= x+1 %>: Loren Ipsum</li>
        <% end %>
    </ul>

## References

* ERB
* Haml
* Markdown
