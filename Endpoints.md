After starting the server (refer [Installation](https://github.com/ReddyKousic/BrushStrokes/wiki/Installation)), by default it will start on `localhost:5000` .


### Endpoints

#### `:5000/`

##### `POST`
Converts the uploaded image to the specified artistic effect.

+ Request (multipart/form-data)
    + Headers
        ```
        Content-Type: multipart/form-data
        ```
    + Body
        - `file`: The image file to be converted (required, type: file)
        - `ChangeType`: The type of artistic effect to apply (`pencil` or `water`) (required, string)
        - `StorageType`: (Optional) The type of storage to use (`local` or omitted for Supabase Storage) (string)

+ Response 200 (application/json)
    + Body
        ```
        {
            "image_url": "URL of the converted image"
        }
        ```

+ Response 400 (application/json)
    + Body
        ```
        {
            "error": "Error message indicating the issue"
        }
        ```

### Example
#### Python
```python
import requests

url = "http://localhost:5000/"
files = {'file': open('example.jpg', 'rb')}
data = {'ChangeType': 'pencil', 'StorageType': 'local'}

response = requests.post(url, files=files, data=data)
print(response.json())
```
#### Postman

![image](https://github.com/ReddyKousic/BrushStrokes/assets/85285392/28a87ceb-d82f-4545-951a-52d25fcc0446)
