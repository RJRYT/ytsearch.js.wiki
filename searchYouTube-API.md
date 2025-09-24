# searchYouTube API

## Overview

`searchYouTube(query: string, options?: SearchOptions): Promise<SearchResult[]>`

Fetch YouTube **videos, channels, playlists, movies, or live streams** using a simple wrapper.

## Options

```ts
interface SearchOptions {
  type?: 'video' | 'channel' | 'playlist' | 'movie' | 'live';
  sort?: 'relevance' | 'upload_date' | 'view_count' | 'rating';
  limit?: number;
}
```

## Returns

Returns a structured `SearchResult` object:

* `videos`, `channels`, `playlists`, `movies`, `lives`: arrays of respective result objects
* `metadata`: includes ytPage, userPage, resultRange, estimatedResults, hasNextPage, etc.
* `nextPage()`: fetch the next page of results

## Example

```js
const results = await searchYouTube('lofi hip hop', { type: 'video', limit: 10 });
results.videos.forEach(v => console.log(v.title));
```
