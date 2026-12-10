
# HTML vs Semantic HTML Tags

## HTML

## HTML (HyperText Markup Language) is used to create the structure of a webpage.

## Examples:
- `<div>` – Defines a division or container.
- `<span>` – Defines an inline container.
- `<p>` – Defines a paragraph.
- `<h1>` to `<h6>` – Defines headings.


### Semantic HTML Tags - Semantic tags are HTML elements that clearly describe their meaning and purpose.

  Semantic tag	 Purpose

  <header>	     Defines the header section
  <nav>	         Defines navigation links
  <main>	       Defines the main content
  <section>	     Defines a section of content
  <article>	     Defines independent content
  <aside>	       Defines sidebar or related content
  <footer>	     Defines the footer section
  <figure>	     Represents self-contained media
  <figcaption>	 Provides a caption for med

## #xample  - Non Scemantic tags

```html
<div class="header">
  <h1>My Website</h1>
</div>

<div class="navigation">
  <a href="/">Home</a>
</div>

<div class="content">
  <p>Welcome to my website.</p>
</div>

<div class="footer">
  Copyright 2026
</div>
```

## Scemantic Tags

```html
<header>
  <h1>My Website</h1>
</header>

<nav>
  <a href="/">Home</a>
</nav>

<main>
  <article>
    <p>Welcome to my website.</p>
  </article>
</main>

<footer>
  Copyright 2026
</footer>
```


### Note - Key difference: Both approaches can produce similar visual layouts with CSS, but semantic HTML communicates the meaning and role of each section.

## Benefits:

 1. Improves accessibility.
 2. Helps search engines understand page structure.
 3. Makes code readable and maintainable.
 4. Provides meaningful document structure.