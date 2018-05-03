# Filters syntax

- Each line is a new rule
- By default, each rule considered a case insensitive keyword 
- Unless the rule is RegExp matching to this template `/pattern/flags`
- Lines starting with `//` are comments and ignored

## Examples

```
   // match all videos that contains the word "vlog"
   vlog

   // match all videos containing two or more '!' in a row
   /!{2,}/i
```
