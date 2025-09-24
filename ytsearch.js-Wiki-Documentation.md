# ytsearch.js Wiki Documentation

## 📖 Table of Contents

1. [[Introduction](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#introduction)](#introduction)
2. [[Getting Started](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#getting-started)](#getting-started)
3. [[API Reference](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#api-reference)](#api-reference)

   * [[searchYouTube](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#searchyoutube)](#searchyoutube)
   * [[getPlaylistItems](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#getplaylistitems)](#getplaylistitems)
   * [[getVideoDetails](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#getvideodetails)](#getvideodetails)
4. [[Examples](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#examples)](#examples)
5. [[Error Handling](https://chatgpt.com/g/g-p-68c1086682608191b9844f178712ae3d-ytsearch-js/c/68d2b35d-c380-8326-9cfe-69ace629a537#error-handling)](#error-handling)

---

## Introduction

**ytsearch.js** is a lightweight Node.js wrapper to fetch YouTube content without using the official API. It supports searching **videos, channels, playlists, movies, and live streams**. Playlist fetching includes pagination with user-friendly metadata.

* Works on **Node.js v14+**.
* Supports **ESM & CommonJS**.
* Provides **structured results with metadata**.

---

## Getting Started

### Installation

```bash
npm install ytsearch.js
```

### Importing

**CommonJS:**

```js
const { searchYouTube, getPlaylistItems, getVideoDetails } = require('ytsearch.js');
```

**ES Modules:**

```js
import { searchYouTube, getPlaylistItems, getVideoDetails } from 'ytsearch.js';
```

---

## API Reference

### searchYouTube

```ts
searchYouTube(query: string, options?: SearchOptions): Promise<SearchResult>;
```

**Options:**

```ts
interface SearchOptions {
  type?: "video" | "channel" | "playlist" | "movie" | "live";
  sort?: "relevance" | "upload_date" | "view_count" | "rating";
  limit?: number;
}
```

**Return:**

```ts
interface SearchResult {
  videos: VideoResult[];
  channels: ChannelResult[];
  playlists: PlaylistResult[];
  movies: VideoResult[];
  lives: VideoResult[];
  metadata: SearchResultMeta;
  nextPage: () => Promise<SearchResult | null>;
}
```

**Metadata fields:**

* `estimatedPages`
* `estimatedResults`
* `hasNextPage`
* `ytPage`, `ytPageSize`
* `userPage`, `userPageSize`
* `searchType`, `sortType`
* `query`
* `resultRange`

---

### getPlaylistItems

```ts
getPlaylistItems(playlistId: string, limit?: number): Promise<PlaylistDetailsResult>;
```

**Returns:**

```ts
interface PlaylistDetailsResult {
  playlist: PlaylistInfo;
  videos: PlaylistVideo[];
  metadata: PlaylistMetadata;
  nextPage: () => Promise<PlaylistDetailsResult | null>;
}
```

**PlaylistMetadata fields:**

* `ytPage`, `ytPageSize`
* `userPage`, `userPageSize`
* `hasNextPage`
* `totalVideos`
* `resultRange`
* `expectedPages`

**PlaylistInfo fields:**

* `id`, `title`, `description`, `videoCount`, `viewsCount`
* `thumbnail`, `image`
* `author` object (`name`, `url`, `verified`, `isArtist`)

**PlaylistVideo fields:**

* `type`, `id`, `index`, `title`, `views`, `duration`, `seconds`, `publishedAt`
* `author` object
* `thumbnail`, `image`

---

### getVideoDetails

```ts
getVideoDetails(videoID: string): Promise<VideoDetailsResult>;
```

**VideoDetailsResult fields:**

* `id`, `title`, `description`, `duration`, `views`, `viewsShort`, `uploadDate`
* `channel` object (`id`, `name`, `url`, `avatar`, `subscribers`, `verified`, `isArtist`)
* `likes`, `likesShort`
* `isLive`, `isPrivate`, `isUnlisted`
* `category`, `allowRatings`
* `thumbnail`

---

## Examples

### Search videos

```js
const results = await searchYouTube('lofi hip hop', { type: 'video', limit: 3 });
```

### Search channels

```js
const channels = await searchYouTube('lofi', { type: 'channel', limit: 2 });
```

### Search movies

```js
const movies = await searchYouTube('Marvel', { type: 'movie', limit: 2 });
```

### Search live streams

```js
const lives = await searchYouTube('lofi live', { type: 'live', limit: 1 });
```

### Search playlists

```js
const playlists = await searchYouTube('lofi study', { type: 'playlist', limit: 2 });
```

### Sort by upload date

```js
const latest = await searchYouTube('technology', { type: 'video', sort: 'upload_date', limit: 5 });
```

### Paginate a playlist

```js
const playlist = await getPlaylistItems('PL4QNnZJr8sRPEJPqe7jZnsLPTBu1E3nIY');
console.log(playlist.playlist.title);
playlist.videos.forEach(v => console.log(v.title));

let page = playlist;
while (page.hasNextPage) {
  page = await page.nextPage();
  if (!page) break;
  page.videos.forEach(v => console.log(v.title));
}
```

### Get video details by ID

```js
const details = await getVideoDetails('dQw4w9WgXcQ');
console.log(details.title);
console.log(details.channel.name);
console.log(details.viewsShort);
```

---

## Error Handling

All errors are thrown as `YtSearchError` objects with code, message, and metadata.

**Example:**

```js
try {
  await searchYouTube('', { type: 'video' });
} catch(err) {
  if (err.name === 'YtSearchError') {
    console.error(err.code, err.message, err.metadata);
  }
}
```

**Error Codes:** `INVALID_QUERY`, `INVALID_TYPE`, `INVALID_SORT`, `INVALID_LIMIT`, `PARSE_ERROR`, `NO_RESULTS`, `RATE_LIMIT`, `YOUTUBE_ERROR`, `YOUTUBE_UNAVAILABLE`, `NETWORK_UNAVAILABLE`, `INVALID_PLAYLIST`, `NO_PLAYLIST_RESULTS`, `INVALID_VIDEO`, `UNKNOWN`.