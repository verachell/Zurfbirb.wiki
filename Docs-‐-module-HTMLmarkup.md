The module HTMLmarkup consists of Ruby methods which generate html. 

The main work is done by a general method which most users are not expected to use: `html_element`. Instead, you are encouraged to use pre-made variants of `html_element` designed to generate most commonly used html tags as shown below with examples.

## Commonly used html element methods
Each html generating method takes an arbitrary amount of arguments, of which an optional string argument must be the first argument, followed by an arbitrary number of optional keyword arguments. The keyword arguments are expressed as html attributes. 

In general, usage involves this format: `tag(optional-string, optional-keyword-args)` - see examples below. You will be fine following this pattern, but for those who want more detail, the actual html tags for which methods exist are:
`pg` (for the `<p>` tag), `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `strong`, `em`, `span`, `img`, `a`, `blockquote`, `br`, `button`, `b`, `article`, `aside`, `body`, `caption`, `code`, `col`, `colgroup`, `div`, `embed`, `fieldset`, `figcaption`, `figure`, `footer`, `form`, `head`, `header`, `hr`, `html`, `input`, `label`, `textarea`, `link`, `main`, `menu`, `meta`, `nav`, `meter`, `ol`, `ul`, `li`, `optgroup`, `option`, `pre`, `s`, `script`, `search`, `section`, `select`, `small`, `style`, `svg`, `table`, `td`, `th`, `tbody`, `tfoot`, `thead`, `tr`, `textarea`, `time`, `title`, `area`, `audio`, `canvas`, `dialog`, `hgroup`, `map`, `mark`, `noscript`, `output`, `progress`, `source`, `sub`, `sup`, `track`, `video`, `wbr`

### Examples
- typical usage: `h1("Random color generator", :class =>"text-3xl text-violet-500", :style => "text-decoration:underline")`
- no keywords: `title("Random color generator")`
- no text: `link(:rel => "stylesheet", :type => "text/css", :href => "/assets/styles/out.css")`
- no keywords or text: `hr`
- important: the `<p>` tag corresponds to the `pg` method. This is because there is already a Ruby method `p` for printing.

## open_tag
`open_tag(*args)`
This is a general form of a method for opening a tag - user is not expected to call this much if at all. This is because popular variants are already pre-defined further below. However, this is the definition of `open_tag`:

Store AND print an open-only tag for the html element defined by `:tag`. if `:tag` is not specified in arguments, it is assumed to be `div`. This tag is printed and also returned as a variable in the form of a hash whose keys are `:open` and `:close` and whose values are strings. The strings represent the open and close version of the tag. An example of open_tag is shown below, but read on further for pre-defined popular variants of `open_tag`, which is more likely what you need.

### Example
`my_tag = open_tag(:class => "other", :id => "content")`

This returns `<div class="other" id="content>` as a hash in the `:open` key of the variable you declared (e.g. my_tag) and prints out the open tag. It also saves the close version of the same tag `</div>` in a hash in the variable. To later close the tag, all you need to do is `close_tag(my_tag)` and it will print `</div>` (or whatever type of tag you used).

## Pre-defined variants of open_tag
The following open_tag variants can be used as is with whatever optional keyword arguments you would like. For example, since open_div is a pre-defined variant you can write `open_div(:class => "my-article", :id => "main")`, which would produce html of `<div class="my-article" id="main">`

The same as for the generic open_tag and other functions above, there is no requirement to use keyword arguments in the pre-defined variants of open_tag. For example, you can simply write `open_div` without any arguments to produce `<div>`

The pre-defined variants of open_tag are: `open_head`, `open_body`, `open_nav`, `open_div`, `open_article`, `open_section`, `open_footer`, `open_ol`, `open_ul`, `open_aside`, `open_table`, `open_textarea_required`

## Pre-defined variants of close_tag
As for open_tag, there are also pre-defined variants of close_tag. These do not take any arguments. The pre-defined variants are self-explanatory, so `close_footer` will result in `</footer>`. Here is the list of pre-defined close_tag methods that are available for you to use at any moment: `close_head`, `close_body`, `close_nav`, `close_div`, `close_article`, `close_section`, CONTINUE HERE - there should be a total of 10 of these close_tag methods

This is completely distinct from the behavior of `my_tag = open_tag(:class => "other", :id => "content")` automatically giving the closing using `close_tag(my_tag)`. The general `close_tag` method automatically figures out which way you are using it (either 1. closing the tag corresponding to a tag variable, or 2. using a pre-defined variant of close_tag). It does this by detecting what class of variable is being passed to the underlying `close_tag` method and is not something you need to worry about. Just use it intuitively and it will work.

## Nested html elements
In practice, there are many html elements which are often nested within a line of html. For example, you may wish to have this html where a portion of the paragraph element is enclosed in the <strong> tag:
```html
<p>Why is <strong>this part in bold?</strong> This part is normal again</p>
```

It is possible to use an arbitrary amount of tags nested within a particular tag. This is done via value-only variants of commonly used html element methods.