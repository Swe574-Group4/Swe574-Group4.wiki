## Activity Streams 2.0 standard JSON-LD for our application

Below you will some variables. They correspond to standard fields in our application.

Please go to [**views.py**](https://github.com/Swe574-Group4/Swe574-Group4/blob/main/medicles/views.py) file to investigate them.

```
{
                "@context": "https://www.w3.org/ns/activitystreams",
                "summary": "{} is following {}".format(actor_fullname, target_fullname),
                "type": "Follow",
                "published": published_date,
                "actor": {
                    "type": "Person",
                    "id": actor_profile_url,
                    "name": actor_fullname,
                    "url": actor_profile_url
                },
                "object": {
                    "id": target_profile_url,
                    "type": "Person",
                    "url": target_profile_url,
                    "name": target_fullname,
                }
            }
```