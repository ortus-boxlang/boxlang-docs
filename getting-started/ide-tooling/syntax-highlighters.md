---
description: >-
  Here is a collection of official and unofficial syntax highlighters for
  BoxLang: PrismJS and SyntaxHighlighter
icon: highlighter-line
---

# Syntax Highlighters

Use these highlighters to show BoxLang code in documentation sites, blogs, and web applications.

| Highlighter | Package | Languages | Status |
| --- | --- | --- | --- |
| [PrismJS](#prismjs) | [ortus-boxlang/prism](https://github.com/ortus-boxlang/prism) | `boxlang`, `boxlang-template` | Prism v2, proposed upstream |
| [SyntaxHighlighter](#syntaxhighlighter) | [brush-boxlang](https://github.com/ortus-boxlang/brush-boxlang) | BoxLang brush | Available |

## PrismJS

[PrismJS](https://prismjs.com) is a lightweight, extensible syntax highlighter. BoxLang support is written for **Prism v2** and lives in our fork while it goes through review for the main project.

{% hint style="info" %}
The BoxLang languages are not yet part of the official `prismjs` package. Until they are merged upstream, use our fork: [ortus-boxlang/prism](https://github.com/ortus-boxlang/prism). The pull request is [ortus-boxlang/prism#1](https://github.com/ortus-boxlang/prism/pull/1).
{% endhint %}

{% @github-files/github-code-block url="https://github.com/ortus-boxlang/prism" %}

### 🌐 Languages

There are two languages, matching the two ways you write BoxLang.

| Language ID | Aliases | Use for |
| --- | --- | --- |
| `boxlang` | `bx`, `bxs` | Scripts (`.bxs`) and classes (`.bx`) |
| `boxlang-template` | `bxm` | Templates (`.bxm`) with embedded HTML, CSS, and JavaScript |

Templates work like PHP or CFM pages: everything that is not BoxLang is highlighted as HTML, and the `<style>` and `<script>` blocks are highlighted as CSS and JavaScript.

BoxLang is case-insensitive, and so is the highlighter. The tokens are derived from the official BoxLang ANTLR grammars.

### 📝 Usage

Use the standard Prism language classes on your code blocks:

```html
<pre><code class="language-boxlang">
users = queryExecute( "SELECT * FROM users", {}, { returnType: "array" } )
</code></pre>

<pre><code class="language-bxm">
&lt;bx:output query="users"&gt;#name#&lt;/bx:output&gt;
</code></pre>
```

Build the fork and load the `boxlang` and `boxlang-template` languages the same way as any other Prism v2 language. See the [Prism documentation](https://prismjs.com) for how to load languages.

```bash
git clone https://github.com/ortus-boxlang/prism.git
cd prism
git checkout v2
npm ci
npm run build
```

### 🎨 What Gets Highlighted

| Feature | Examples |
| --- | --- |
| Comments | `//`, `/* */`, doc comments, and nested template comments `<!--- --->` |
| Strings and interpolation | `"Hello #name#"`, escaped `##`, doubled quotes |
| Annotations | `@singleton`, `@cache( timeout = 30, region = "users" )` |
| Attributes | Class, property, function, and component attributes like `accessors=true` or `output=false` |
| Types | Internal types (`numeric`, `query`, `struct`) and any class name or path in a type position, like `models.User[]` |
| Return formats | `returnFormat="json"`, `returnType: "array"` |
| Scopes | `variables`, `local`, `arguments`, `this`, `super`, `static`, `attributes`, `caller`, `thread`, `bxThread`, `application`, `session`, `request`, `server`, `cluster`, `client`, `url`, `form`, `cgi`, `cookie`, `bxFile`, `bxHttp` |
| Modifiers | `public`, `private`, `remote`, `package`, `static`, `final`, `abstract`, `default`, `var`, `required` |
| Sets | `set{ 1, 2, 3 }` |
| Components | `bx:` components in scripts, and `<bx:script>` and expression tags (`bx:set`, `bx:if`) in templates |
| SQL | Inside `queryExecute()` and `<bx:query>` |
| Template interpolation | `#expr#` inside `<bx:output>`, `<bx:query>`, and `bx:` tag attributes, and in HTML attribute values inside them |

Scopes are tokenized as `scope` with the `variable` alias, modifiers as `modifier` with the `keyword` alias, and internal types and return formats as `builtin-type` and `return-format` with the `builtin` alias. Most themes color `variable` like plain text, so add your own style for `.token.scope` if you want scopes to stand out:

```css
.token.scope {
    color: #fd971f;
}
```

### 🖼️ Screenshots

#### Script

<figure><img src="../../.gitbook/assets/prism-boxlang-script.png" alt="BoxLang script highlighted with PrismJS"><figcaption></figcaption></figure>

#### Class

<figure><img src="../../.gitbook/assets/prism-boxlang-class.png" alt="BoxLang class highlighted with PrismJS"><figcaption></figcaption></figure>

#### Template

<figure><img src="../../.gitbook/assets/prism-boxlang-template.png" alt="BoxLang template highlighted with PrismJS"><figcaption></figcaption></figure>

#### Light Theme

<figure><img src="../../.gitbook/assets/prism-boxlang-template-light.png" alt="BoxLang template highlighted with PrismJS using a light theme"><figcaption></figcaption></figure>

### 🎬 Demo

A recording of the script, class, and template highlighting live as code is typed: [prism-boxlang-demo.mp4](../../.gitbook/assets/prism-boxlang-demo.mp4).

### ⚠️ Limitations

{% hint style="warning" %}
* SQL is highlighted inside `queryExecute()` and `<bx:query>`, but not inside script-style `bx:query` bodies.
* Custom class names are highlighted as types in parameter, `var`, `catch`, `castas`, and return positions.
* In templates, `#` is only treated as interpolation inside `<bx:output>`, `<bx:query>`, and `bx:` tag attributes, matching how the runtime evaluates templates.
{% endhint %}

## SyntaxHighlighter

BoxLang brush module for [SyntaxHighlighter](https://github.com/syntaxhighlighter/syntaxhighlighter).  Please check out the instructions on how to build your own SyntaxHighligther and add custom brushes.

{% @github-files/github-code-block url="https://github.com/ortus-boxlang/brush-boxlang" %}

### Installation

```bash
npm install brush-boxlang
```

### Example

```javascript
SyntaxHighlighter.brushes.BoxLang = require('brush-boxlang').default;
SyntaxHighlighter.all();
```
