## Clean up Github snapshot releases

Should probably do this every once in a while.
Maybe I can make it part of a release cycle but I'm not sure where to put it at the moment.

```
for r in $(hub release | grep '[0-9]*-SNAPSHOT' | xargs); do hub release delete $r && echo "Deleted $r"; done
```
