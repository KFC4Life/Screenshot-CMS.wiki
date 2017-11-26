# Apache2

# NGiNX

# ShareX
```
{
  "Name": "Screenshot CMS",
  "DestinationType": "ImageUploader",
  "RequestType": "POST",
  "RequestURL": "http://i.example.com/screenshots/upload",
  "FileFormName": "file",
  "Arguments": {
    "key": "your-key",
    "file": "%guid"
  },
  "ResponseType": "Text",
  "URL": "$json:screenshot.url$"
}
```