Compilation of useful code snippets using ML:

## Dataset Archive in Parallel

### Parallel compression with symlink dereference

```sh
alias tarbz='tar --use-compress-program=lbzip2'
tarbz -cfh file.tar.gz /path/to/dataset
```

## Dataset Validation and Cleanup

### Count files or directories

```sh
find data/store/videos/train/*/* -maxdepth 0 -type f | wc
find data/store/videos/train/*/* -maxdepth 0 -type d | wc
find frames-1fps/val -type d -empty | wc
```

### Count distinct suffixes

```sh
find data/store/videos/train/*/* -type f | perl -ne 'print $1 if m/\.([^.\/]+)$/' | sort -u
```

## Download/Upload from/to S3

```py
from ml import hub
path = 'weights/yolov5x-store.pt'
hub.upload_s3(path, 'pretrained', 'detection/yolo')
hub.download_s3('pretrained', 'detection/yolo/yolov5x-store.pt')
```

## Download from Google Drive

```py
from ml import hub
fid = '1I7OjhaomWqd8Quf7o5suwLloRlY0THbp'
path = 'WiderPerson.zip'
hub.download_gdrive(fid, path)
```