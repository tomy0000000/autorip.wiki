One-off ripping on macOS

## `~/.abcde.conf`

```shell
OUTPUTFORMAT='${TRACKNUM}-${TRACKFILE}'
CDDBMETHOD=cddb
CDDBURL="http://gnudb.gnudb.org/~cddb/cddb.cgi"
```

## Command

```shell
TIMESTAMP="$(date '+%Y%m%d_%H%M%S')"
OUTPUTDIR="${TIMESTAMP}"
OUTPUTDIR="${OUTPUTDIR}" abcde -N -o flac
```
