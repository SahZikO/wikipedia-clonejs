# Wikipedia search

A search page for Wikipedia articles, written in plain JavaScript. You type a query and get the top 10 matching articles from the Wikipedia API, each with its title, link and a snippet of the text. Results open the full article in a new tab. There is also a light and dark theme toggle.

Try it here: https://sahziko.github.io/wikipedia-clonejs/

## How it works

`script.js` calls the MediaWiki search endpoint with `fetch`:

```
https://en.wikipedia.org/w/api.php?action=query&list=search&format=json&origin=*&srlimit=10&srsearch=<query>
```

`origin=*` lets the browser make the request without a CORS error. Each result's `pageid` becomes a link of the form `https://en.wikipedia.org/?curid=<pageid>`.

To run it locally, open `index.html` in a browser.
