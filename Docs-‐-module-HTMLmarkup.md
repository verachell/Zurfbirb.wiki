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
In practice, there are many html elements which are often nested within a line of html. For example, you may wish to have this html where a subset of the paragraph element is enclosed within a `<strong>` tag:
```html
<p>Why is <strong>this part in bold?</strong> This part is normal again</p>
```

Yes, it is possible in Zurfbirb to do this. You can use an arbitrary amount of html tags nested within a particular html tag. This is done via value-only variants of commonly used html element methods. Unlike the standard html-generating methods which have been described above, value-only variants are not printed to standard output during method execution, instead only their string value is returned. An example will be shown to make it clearer. These value-only variants are suffixed by `_v`, so for example the value-only variant of `em` is `em_v`. Here is an example of how to use these variants:

If you wanted to nest a span within a paragraph, like this:
```html
<p style="text-align:center"><span style="background-color:white">This text is in white</span></p>
```
You would do it like this, where any nested html elements are suffixed with `_v`

```ruby
pg(span_v("This text is in white", :style => "background-color:white"), :style => "text-align:center")
```
The above is just one example - you can nest whatever you like in any place you like. 

So how does nesting work in the more general sense? If you want element(s) inside of another element (e.g. a span inside a pg), the inner element(s) ruby method names need to be suffixed with `_v`. Therefore, pg for paragraph is handled normally, which means it will be printed (actually via the puts command). But the span needs to be suffixed with `_v` i.e. `span_v` to indicate we want its value only. The value-only version of span is then passed as a string into the `pg` method, this way the span part isn't printed twice. You can see from the example above that the argument background-color white belongs to `span_v` while text-align center belongs to the `pg` method. `_v` versions of commonly used, but not all, html generating methods have been defined in the Zurfbirb core. These are:

`em_v`, `strong_v`, `button_v`, `b_v` (for the deprecated `<b></b>`), `img_v`, `a_v`, `span_v`, `svg_v`, `button_v`, `small_v`, `embed_v`, `s_v`, `sup_v`, `sub_v`, `time_v`, `th_v`, `td_v`

**Note:** If any `_v` methods you wish to use are missing, either follow the pattern in the Zurfbirb core to add your own ones in your copy of the core, or raise an issue on the repo and I will be more than happy to add those ones in.

**Things you won't need `_v` variants for:** Elements which most commonly open or close on one line and have other html elements nested within them anyway (e.g. div, head, body, footer, ol, ul), have instead been provided with open and close methods for clarity and ease of use, e.g. `open_div`, `close_div`, `open_head`, `close_head`, etc. So you should never need to use `_`v to nest into a div, head, body, footer, etc - instead, single-line html methods have been provided to open and close div, head, body, footer, etc.

#### The take-home message for nested elements
A commonsense approach has been taken in defining the html methods in Zurfbirb, where you shouldn't need to use `_v` often. You should mainly only need to use `_v` on `em`, `strong`, `span` - text which is typically nested within other text on the same line. The full list of `_v` methods is given above.

TO-DO fix bug in issue, ALSO, span_v is defined twice - did I mean it to define something else the 2nd time???

list the full 10 close_tag methods

This completes the module HTMLmarkup documentation. 
