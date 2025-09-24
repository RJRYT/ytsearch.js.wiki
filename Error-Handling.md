# Error Handling

All errors in **ytsearch.js** are standardized using the `YtSearchError` class. This allows you to handle errors programmatically and access metadata for debugging.

## Example

```js
import { searchYouTube } from 'ytsearch.js';

searchYouTube('invalid query', { type: 'video' })
  .then(results => console.log(results))
  .catch(err => {
    if(err.name === 'YtSearchError') {
      console.error('Error Code:', err.code);
      console.error('Message:', err.message);
      console.error('Metadata:', err.metadata);
    } else {
      console.error('Unexpected error:', err);
    }
  });
```

## Possible Error Codes

* `INVALID_QUERY` - Empty or invalid search query
* `INVALID_TYPE` - Invalid search type option
* `INVALID_SORT` - Invalid sort option
* `INVALID_LIMIT` - Limit outside allowed range
* `PARSE_ERROR` - Failed to parse YouTube data
* `NO_RESULTS` - No results found
* `RATE_LIMIT` - YouTube rate-limited request
* `YOUTUBE_ERROR` - General YouTube API/page error
* `YOUTUBE_UNAVAILABLE` - YouTube service unavailable
* `NETWORK_UNAVAILABLE` - Network error
* `INVALID_PLAYLIST` - Playlist ID invalid
* `NO_PLAYLIST_RESULTS` - No videos in playlist
* `INVALID_VIDEO` - Video ID invalid
* `UNKNOWN` - Unclassified error
