### Multi Row In Progress Report

The Multi Row In Progress Report is available in both CSV and XLS. When you retrieve the file using the instructions above, you will receive the file in CSV. To get the file in XLS, adjust your call.


```json
GET /api/v1/exports/:export_id/export_files/:export_file_id?file_format=xls
```

#### Curl Example

```json
$ curl -n https://api.webadmit.org/api/v1/exports/:export_id/export_files/:export_file_id?file_format=xls \
-H "x-api-key: 0123456789abcdef0123456789abcdef"
```


#### Response Example

```json
HTTP/1.1 200 OK
```

```json
}
  {
  "export_files": {
    "id": 74780,
    "href": "/api/v1/exports/86466/export_files/74780",
    "export_id": 86446,
    "status": "Available",
    "download_url": "https://webadmit-production.s3.amazonaws.com/l3sc30gaap9dsis3cfg71k3jb8mx?response-content-disposition=attachment%3B%20filename%3D%22In-Progress-Applicants.xls?%22&Expires=1425359248&response-content-type=application%2Fxls&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAW6YGEJKFYEJIXVGH%2F20261105%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261105T153756Z&X-Amz-Expires=30&X-Amz-SignedHeaders=host&X-Amz-Signature=ca7ed1b76f2913e49f106e7ca60fe20417f14ef3de36a4ff7c5d5c16c22f89fc"
  }
}
```

If you attempt to retrieve other reports that are not available in XLS using the additional command ‘?file_format=xls,' the system will return an error message letting you know that format is not available.

#### Invalid Format Response Example

```json
{
  "message": "'file_format' parameter is only supported for Multi Row In Progress Reports. Please review the documentation and try again."
}
```
