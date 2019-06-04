### API calls Itunes
|Model|Itunes API route||
|---|---|---|
|Movie|||
|Documentary|||
|Serie|||
|Podcast|||
|Audiobook|||

```js
fetch("https://cors-anywhere.herokuapp.com/https://itunes.apple.com/search?media=movie&term=jack")
.then((response) => response.json())
.then((data) => {
  data.results.forEach((result) => {
    console.log(`${result.trackName}(${result.releaseDate.substring(0,4)}) [${result.kind}]`)
  })
});
```