# HTML Elements and Semantic HTML

Semantic HTML elements describe the purpose or meaning of their content. They improve
readability, accessibility, maintainability, and SEO.

## HTML5 Page Structure Elements

| Tag | Purpose |
| --- | --- |
| `<header>` | Introductory or navigation content for a page or section |
| `<nav>` | Main navigation links |
| `<main>` | The page's main and unique content; use only once per page |
| `<section>` | A thematic grouping of related content |
| `<article>` | Independent, self-contained content |
| `<aside>` | Related or supplementary content |
| `<footer>` | Closing or footer content for a page or section |

Example:

```html
<header>
  <h1>My Website</h1>
</header>

<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

<main>
  <article>
    <h2>Article Title</h2>
    <p>Article content</p>
  </article>

  <aside>
    <p>Related information</p>
  </aside>
</main>

<footer>
  <p>Copyright 2026</p>
</footer>
```

## HTML5 Content and Media Elements

| Tag | Purpose |
| --- | --- |
| `<figure>` | Self-contained image, illustration, code, or other media |
| `<figcaption>` | Caption for a `<figure>` |
| `<mark>` | Text highlighted for reference or relevance |
| `<time>` | A date or time with machine-readable meaning |
| `<audio>` | Embedded sound content |
| `<video>` | Embedded video content |
| `<source>` | A media resource for `<audio>` or `<video>` |

Example:

```html
<figure>
  <img src="./image_tag.jpeg" alt="Laptop on a desk">
  <figcaption>A laptop used for frontend development</figcaption>
</figure>

<p>Posted on <time datetime="2026-12-09">December 9, 2026</time>.</p>
```

## Text-Level Semantic Elements

### `<em>` and `<strong>`

`<em>` vs `<strong>` in HTML

  - Both `<em>` and `<strong>` are semantic HTML tags used to emphasize text, but they communicate different meanings.

  1) `<em>` – Emphasis
          - Indicates stress emphasis on a particular word or phrase.
          - Usually displayed in italic by default.
          - Screen readers may convey the emphasis through speech.
          
      Ex:
     ```html
     <p>
       You <em>must</em> complete this task.
     </p>
     ```
  
  2) `<strong>` – Strong Importance
              - Indicates that text has strong importance, seriousness, or urgency.
              - Usually displayed in bold by default.
              - Provides semantic importance to the content.
              - Screen readers may announce it with emphasis.
        
     Ex:
     ```html
     <p>
       <strong>Warning!</strong> Do not switch off the computer.
     </p>
     ```


### Text Tag Purpose

| Tag | Purpose |
| --- | --- |
| `<i>` | Text in an alternate voice or mood |
| `<b>` | Draw attention to text without adding importance |
| `<em>` | Stress emphasis |
| `<strong>` | Strong importance |


## Heading Tags

   - HTML provides six heading tags, from `<h1>` to `<h6>`, to define headings and subheadings on a webpage.
   - They help organize content into a meaningful hierarchy and improve readability, accessibility, and SEO.


## Types of Heading Tags

| Tag | Purpose | Default size |
| --- | --- | --- |
| `<h1>` | Main heading | Largest |
| `<h2>` | Major section heading | Large |
| `<h3>` | Subsection heading | Medium |
| `<h4>` | Sub-subsection heading | Smaller |
| `<h5>` | Lower-level heading | Small |
| `<h6>` | Lowest-level heading | Smallest |

## Important Rules for Heading Tags
   1. HTML provides six heading levels: H1 to H6.
   2. Use headings in a logical hierarchical order.
   3. Use `<h1>` for the main page topic.
   4. Use `<h2>` for major sections.
   5. Use `<h3>` for subsections under H2.
   6. Don't use heading tags just to make text bigger or bold; use CSS for styling.
   7. Don't skip heading levels unnecessarily.

## Note - Remember this distinction:
        - `<h1>` to `<h6>` → Content hierarchy.
        - `<strong>` → Importance.
        - `<em>` → Stress emphasis.
        - `<b>` → Visual attention.
        - `<i>` → Alternate voice or mood.

## General and Presentational Elements

These elements are valid HTML elements, but they should not be considered the same as
HTML5 structural semantic elements:

| Tag | Purpose | Semantic status |
| --- | --- | --- |
| `<b>` | Draw attention to text | Presentational |
| `<i>` | Text in an alternate voice or mood | Presentational |
| `<br>` | Insert a line break | Not structural or thematic |
| `<div>` | Generic block-level container | Non-semantic |
| `<span>` | Generic inline container | Non-semantic |

Use `<strong>` or `<em>` instead of `<b>` or `<i>` when the text needs to communicate
importance or emphasis. If an element needs only visual formatting, use CSS.


## Paragraph and Thematic Break Elements

 1. Paragraph Tag – `<p>`

    - Used to define a paragraph of text.
    - It is a block-level element.
    - Browsers automatically add some margin before and after paragraphs.

    Ex:
    ```html
    <p>HTML stands for HyperText Markup Language.</p>
    <p>It is used to structure web pages.</p>
    ```

 2. Line Break Tag – `<br>`

   - Used to break a line without starting a new paragraph.
   - It is a void element (no closing tag).

   Ex:
    ```html
    <p>
      Amit Kumar<br>
      Frontend Developer<br>
      India
    </p>
    ```


 3. Horizontal Rule Tag – `<hr>`

    - Used to create a thematic break between content sections.
    - It is a void element.
    - By default, browsers display it as a horizontal line.



## Semantic List Elements

 ## HTML lists are used to group related information in a structured format. HTML provides three main types of lists.

   1. Ordered List (`<ol>`)
   2. Unordered List (`<ul>`)
   3. Description List (`<dl>`)
   4. Nested List


    1. Ordered List – `<ol>` ---> An ordered list displays items in a specific sequence, usually using numbers.

        Ex:
        ```html
        <h2>Steps to Learn React</h2>
        <ol>
          <li>Learn HTML</li>
          <li>Learn CSS</li>
          <li>Learn JavaScript</li>
          <li>Learn React</li>
        </ol>
        ```

        ## Important `<ol>` attributes

        Attribute	Purpose

        type="1"	Numbers (default)
        type="A"	Uppercase letters
        type="a"	Lowercase letters
        type="I"	Uppercase Roman numbers
        type="i"	Lowercase Roman numbers
        start="5"	Starts numbering from 5
        reversed	Displays numbering in reverse order

        Ex (Output: C, D, E):
        ```html
        <ol type="A" start="3">
          <li>HTML</li>
          <li>CSS</li>
          <li>JavaScript</li>
        </ol>
        ```

   2. Unordered List – `<ul>` ---> An unordered list displays items using bullet points instead of numbers.

        Ex:
        ```html
        <h2>Frontend Technologies</h2>
        <ul>
          <li>HTML</li>
          <li>CSS</li>
          <li>JavaScript</li>
          <li>React</li>
        </ul>
        ```

        ## Important CSS list-style-type values
          
        | Value | Appearance |
        | --- | --- |
        | `disc` | Filled circle |
        | `circle` | Empty circle |
        | `square` | Square bullet |
        | `none` | No bullet |

        Ex:
        ```css
        ul {
          list-style-type: none;
        }
        ```
    
    3. Description List – `<dl>` ---> A description list is used to display terms along with their descriptions.

        ## It uses three tags:  

            - `<dl>` – Defines the description list.
            - `<dt>` – Defines the term.
            - `<dd>` – Defines the description.

        Ex:
        ```html
        <dl>
          <dt>HTML</dt>
          <dd>HyperText Markup Language</dd>
          <dt>CSS</dt>
          <dd>Cascading Style Sheets</dd>
          <dt>JS</dt>
          <dd>JavaScript</dd>
        </dl>
        ```

    4. Nested Lists ---> A nested list means placing one list inside another list.
        
       Ex:
       ```html
       <ul>
         <li>Frontend
           <ul>
             <li>HTML</li>
             <li>CSS</li>
             <li>JavaScript</li>
           </ul>
         </li>
         <li>Backend
           <ul>
             <li>Python</li>
             <li>Node.js</li>
           </ul>
         </li>
       </ul>
       ```


## Links and Images

 ## `<a>` – Used to create hyperlinks and navigate between pages or resources.
 ## `<img>` – Used to display images on a webpage.


 1. Anchor Tag – `<a>`  ---> The anchor tag is used to create hyperlinks. It allows users to navigate to another webpage, website, file, email address, or a specific section of the same page.

     Syntax:
     ```html
     <a href="URL">Link Text</a>
     ```

     Ex:
     ```html
     <a href="https://www.google.com">Visit Google</a>
     ```


## Important attributes of `<a>`

| Attribute | Purpose |
| --- | --- |
| `href` | Specifies the destination URL |
| `target` | Specifies where to open the link |
| `rel` | Defines the relationship between the current and linked documents |
| `download` | Downloads the linked resource |
| `title` | Provides additional information |


 ## Target ---> There are four commonly used target values:

| Value | Description |
| --- | --- |
| `_self` | Opens in the same tab (default) |
| `_blank` | Opens in a new tab/window |
| `_parent` | Opens in the parent browsing context |
| `_top` | Opens in the top-level browsing context |

Ex:
```html
<a href="https://www.google.com"
   target="_blank"
   rel="noopener noreferrer">
  Open Google
</a>
```
            

 2. Different Types of Links --->

     1. Absolute URL --> Points to a complete external URL.

         Ex:
         ```html
         <a href="https://www.google.com">Google</a>
         ```

     2. Relative URL --> Points to a resource within your website.

        Ex:
        ```html
        <a href="/about.html">About Us</a>
        ```

     3. Email Link --> Opens the default email application.

        Ex:
        ```html
        <a href="mailto:amit@example.com">Send Email</a>
        ```
    
     4. Telephone Link --> Allows users to initiate a phone call on supported devices.

        Ex:
        ```html
        <a href="tel:+919876543210">Call Us</a>
        ```
    
     5. Internal Page Navigation --> Navigates to a particular section of the same page.

        Ex:
        ```html
        <a href="#contact">Go to Contact</a>
        <h2 id="contact">Contact Section</h2>
        ```

         

 3. Image Tag – `<img>` ---> The image tag is used to display images on a webpage.
              - It is a void element, meaning it doesn't require a closing tag.

     Syntax:
     ```html
     <img src="image.jpg" alt="Description">
     ```

     Ex:
     ```html
     <img
       src="./image_tag.jpeg"
       alt="Laptop"
       width="200"
       height="200"
     />
     ```
    
    ## Important attributes of `<img>`
         
    | Attribute | Purpose |
    | --- | --- |
    | `src` | Specifies the image path |
    | `alt` | Provides alternative text |
    | `width` | Sets image width |
    | `height` | Sets image height |
    | `loading` | Controls loading behavior |
    | `title` | Provides additional information |

## Understanding alt ---> The alt attribute provides alternative text when an image cannot be displayed and makes image content accessible to screen-reader users.

  Ex:
  ```html
  <img
    src="./image_tag.jpeg"
    alt="Laptop placed on a wooden desk"
  />
  ```

## Understanding loading ---> 
 Two important values:
    - lazy –> Loads the image when it approaches the viewport.
    - eager –> Loads the image immediately (default).
 For important above-the-fold images, avoid lazy loading if it would delay rendering.

  Ex:
  ```html
  <img
    src="./image_tag.jpeg"
    alt="Product image"
    loading="lazy"
  />
  ```

# Can We Use `<img>` Inside `<a>`?
    
   Yes! This is frequently used to make an image clickable.    
Ex:
```html
<a href="https://www.google.com">
  <img
    src="./image_tag.jpeg"
    alt="Visit Google"
    width="150"
  />
</a>
```

## Audio and Video

HTML5 provides built-in elements for playing audio and video in the browser without external plugins.

- `<audio>` embeds sound content.
- `<video>` embeds video content.

These elements are commonly used on media websites, in online courses, and in web applications.

### Audio

Use the `<audio>` element to add sound to a webpage:

```html
<audio controls>
  <source src="music.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```

The browser displays an audio player with playback controls.

#### Audio Attributes

| Attribute | Purpose |
| --- | --- |
| `controls` | Displays audio controls. |
| `autoplay` | Starts playback automatically. |
| `loop` | Repeats the audio continuously. |
| `muted` | Starts playback muted. |
| `preload` | Specifies how much audio to preload. |
| `src` | Specifies the audio file location. |

### Video

Use the `<video>` element to add video to a webpage:

```html
<video width="500" height="300" controls>
  <source src="movie.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```