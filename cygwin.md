### dot.sh

```
DOT_FILE=$1

CDIR=`pwd | xargs cygpath -w`
BASE=`basename $DOT_FILE .dot`
dot -Tsvg $DOT_FILE > $BASE.svg

cmd /c start chrome file://$CDIR/$BASE.svg

```

###  mp4nal.sh
```
FILE=$1

BASE=`basename $FILE .mp4`

ffmpeg -i $FILE -an -vcodec copy $BASE.h264

```

###  SCP GET
```
REMOTE=${1}
LOCAL=${2}

if [ -z "$REMOTE" ] || [ -z "$LOCAL" ] ; then
    echo "Usage) $0 {REMOTE_PATH} {LOCAL_PATH}";
    exit;
fi

ID=id
IP=192.168.10.122
PORT=6024
PASSWD=passwd

sshpass -f ${PASSWD} scp -r -P ${PORT} ${ID}@${IP}:${REMOTE} ${LOCAL}
```
