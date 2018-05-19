## Filters syntax
- Each line is a new rule
- By default, each rule considered a case insensitive keyword 
- Unless the rule is RegExp matching to this template `/pattern/flags`
- Lines starting with `//` are comments and ignored

### Examples

```
   // match all videos that contains the word "vlog"
   vlog

   // match all videos containing two or more '!' in a row
   /!{2,}/i
```
**When using RegExp DO NOT use the global ('g') flag or you'll have undesired results**

## Notes
- ALL videos, comments, playlists of matching channels are blocked too
- Video title also matches in playlist name
- Channel name also matches users in comments/chat sections
- Comment content also matches livestreams chat replies