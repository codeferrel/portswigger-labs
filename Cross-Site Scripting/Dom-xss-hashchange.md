Lab: DOM XSS in jQuery selector sink using a hashchange event

This lab contains a DOM-based cross-site scripting vulnerability on the home page. It uses jQuery's $() selector function to auto-scroll to a given post, whose title is passed via the location.hash property.
To solve the lab, deliver an exploit to the victim that calls the print() function in their browser. 
![Before Solve the lab](image/xss5b.png)

1. How the Vulnerable Code Works

Inside the lab's homepage, there is a JavaScript snippet that listens for changes to the URL fragment (#) and passes that value directly into jQuery's $() selector function:
javascript

$(window).on('hashchange', function(){
    var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')');
    if (post) post.get(0).scrollIntoView();
});

• $(window).on('hashchange', ...): The code only executes when the URL hash changes while the user is already on the page.
• $() (jQuery Selector Sink): Older versions of jQuery treat a string passed into $() as HTML to be parsed and created in the DOM if it contains HTML tags (like <img>), rather than treating it as a CSS selector.
![Proses](image/xss5p1.png)

After solve the lab 
![Proses](image/xss5a.png)