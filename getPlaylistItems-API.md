# getPlaylistItems API

## Overview

`getPlaylistItems(playlistId: string, limit?: number): Promise<PlaylistDetailsResult>`

Fetch a **YouTube playlist** with metadata, videos, and paginated access.

## Parameters

* `playlistId` (string) - Required. YouTube playlist ID.
* `limit` (number) - Optional. Number of videos per user-facing page (default 50). Must be 10–100.

## Returns

Returns `PlaylistDetailsResult` object:

* `playlist`: PlaylistInfo object (title, author, videoCount, description, thumbnail, etc.)
* `videos`: Array of PlaylistVideo objects
* `metadata`: Includes ytPage, ytPageSize, userPage, userPageSize, hasNextPage, totalVideos, resultRange, expectedPages
* `nextPage()`: Async function to fetch next page of videos or null if no more

## Example

```js
const playlist = await getPlaylistItems('PL4QNnZJr8sRPEJPqe7jZnsLPTBu1E3nIY', 50);
console.log(playlist.playlist.title);
playlist.videos.forEach(v => console.log(v.title));
let next = playlist;
while(next.hasNextPage) {
  next = await next.nextPage();
  if(!next) break;
  next.videos.forEach(v => console.log(v.title));
}
```
