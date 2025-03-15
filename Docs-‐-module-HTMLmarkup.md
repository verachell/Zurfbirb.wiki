The module HTMLmarkup consists of Ruby methods which generate html. The main work is done by a general method which most users are not expected to use: `html_element`. Instead, you are encouraged to use pre-made variants of `html_element` designed to generate most commonly used html tags as shown below with examples.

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




