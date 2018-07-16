[GitLab][gitlab]'s markdown compiler has some special features. You can read more about GitLab Flavored Markdown (GFM) at [GitLabs's docs][docs] or at [GitLab's repository][repo].

### Other Useful Links

* [Personal access tokens][auth]
* [Markdown API][api]

## StyleSheets

GitLab uses ReactJS in front-end. MarkdownPreview uses a stylesheet based on rendered ReactJS stylesheets. You can find such stylesheet using developer tools of your browser (e.g. Developers' Tools -> Resources in Safari, Sources in Chrome, and Style Editor in Firefox) while viewing some _.md_ file on [GitLab][gitlab].
<img width="900" alt="image" src="https://user-images.githubusercontent.com/24562441/42735293-a21eecf6-8866-11e8-8634-9c855502d0bf.png">

Some changes are necessary to make it compatible with output of API an proper for use at MarkdownPreview:

* add high-level css tweaks:
```css
* {
    box-sizing: border-box;
}

body {
    width: 980px;
    margin-right: auto !important;
    margin-left: auto !important;
}
```
* change all relative URLs to absolute ones starting with _https://assets.gitlab-static.net/assets/_
* change `.wik`, `.file-holder`, `.file-holder .file-content`, and `.file-holder .file-content.wiki` selectors to `.markdown-body` selectors
* add GitLab's License

Please use a diff tool, check everything and take a look at history of _css/gitlab.css_ before changing anything.

## JavaScripts

GitLab uses JavaScript to beautify some parts of output which have `js-*` class. Syntax highlighting is done on tags with `js-syntax-highlight` class. Math rendering using [KaTeX][katex] is done on tags with `js-render_math` class. [Mermaid][mermaid] rendering is done on tags with `js-render-mermaid` class.

In addition to external javascripts, MarkdownPreview uses a script based on [render_gfm][render_gfm], [syntax_highlight][syntax_highlight], [render_math][render_math], and [render_mermaid][render_mermaid] from GitLab's repository.  
Those files are written using jQuery. To avoid adding another not so lightweight dependency, scripts converted to pure js. [This reference][youmightnotneedjquery] may be useful to convert jQuery to pure js.

> **Note**:
> We don't use js codes of [lazy_loader][lazy_loader] for some reasons.
> Image loading is done in main python classes.
> See [#23][#23] for more details.

## Example Markdown

``````markdown
Title
===
Example text.

## Subtitle

> **Note**: 
> Some notes here.

We have a `python` script to calculate $`e = m\cdot c^2`$.

```math
e = m\cdot c^2
```

```python
if __name__ == '__main__':
  main()
```

```mermaid
graph TD;
  A-->B;
  A-->C;
  B-->D;
  C-->D;
```

``````

[#23]: https://github.com/facelessuser/MarkdownPreview/pull/23
[gitlab]: https://gitlab.com
[docs]: https://docs.gitlab.com/ee/user/markdown.html
[repo]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/user/markdown.md
[auth]: https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html
[api]: https://docs.gitlab.com/ee/api/markdown.html
[render_gfm]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/app/assets/javascripts/behaviors/markdown/render_gfm.js
[syntax_highlight]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/app/assets/javascripts/syntax_highlight.js
[render_math]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/app/assets/javascripts/behaviors/markdown/render_math.js
[render_mermaid]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/app/assets/javascripts/behaviors/markdown/render_mermaid.js
[lazy_loader]: https://gitlab.com/gitlab-org/gitlab-ce/blob/master/app/assets/javascripts/lazy_loader.js
[katex]: https://khan.github.io/KaTeX/
[mermaid]: https://mermaidjs.github.io
[youmightnotneedjquery]: http://youmightnotneedjquery.com