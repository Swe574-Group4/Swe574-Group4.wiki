## Web Annotation Data Model standard JSON-LD for our application

Below you will some variables. They correspond to standard fields in our application.

Please go to [**views.py**](https://github.com/Swe574-Group4/Swe574-Group4/blob/main/medicles/views.py) file to investigate them.

```
{
                        "@context": "http://www.w3.org/ns/anno.jsonld",
                        "id": f'http://localhost:8000/article/{article_id}',
                        "type": "Annotation",
                        "body": {
                            "type": "TextualBody",
                            "purpose": "tagging",
                            "value": annotation_input,
                            "format": "text/plain"
                        },
                        "target": {
                            "source": f'http://localhost:8000/article/{article_id}',
                            "selector": {
                                "type": "TextPositionSelector",
                                "start": startIndex,
                                "end": endIndex
                            },
                            "text": user_def_annotation_key
                        },
                        "creator": {
                            "id": request.user.id,
                            "type": "Person",
                            "name": str(request.user),
                            "nickname": "pseudo",
                            "email_sha1": request.user.email
                        },
                        "created": str(datetime.datetime.now().date())
                    }
```