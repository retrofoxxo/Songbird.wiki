/search
-- 
```
{"id":"12345", "facebook_id":"122102047148149148", "collected": 1, "image": {"url": "/test.png", "status": "completed"}, "artist_name":"Retrofoxxo", "biography":{"text":"I'm a fox", "site":"Fox Music", "license":{"attribution-url":"http://www.google.com", "url":"http://www.google.com"}}, "artist_updates":[{"title": "test", "id": 123456, "facebook_id":"122102047148149148", "description": "testing video's :>", "comment_count": 1, "like_count": 1, "liked": 0, "comments": [{"id": 1234567, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "testing comments"}], "cover_image": {"src": "/test.png", "height": 100}, "artist":{"artist_name": "zilch", "id": 123456}, "type": "video", "url": "https://www.youtube.com/watch?v=nDvrAyj9x0o"}], "tracks":[{"title":"Foxxo & Friends", "purchase_url":"/purchase", "cover_image": {"src":"/test.png"}, "id":123456, "url":"/test.mp3"}]}
```
/artists/trending
--
```
[{"id":"12345", "artist_name":"Retrofoxxo", "collected": 1, "image": {"url": "/test.png", "status": "completed"}, "artist_name":"Retrofoxxo"}]
```
/artists/(ID)
--
```
{"id":"12345", "facebook_id":"122102047148149148", "collected": 1, "image": {"url": "/test.png", "status": "completed"}, "artist_name":"Retrofoxxo", "biography":{"text":"I'm a fox", "site":"Fox Music", "license":{"attribution-url":"http://www.google.com", "url":"http://www.google.com"}}, "artist_updates":[{"title": "test", "id": 123456, "facebook_id":"122102047148149148", "description": "testing video's :>", "comment_count": 1, "like_count": 1, "liked": 0, "comments": [{"id": 1234567, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "testing comments"}], "cover_image": {"src": "/test.png", "height": 100}, "artist":{"artist_name": "zilch", "id": 123456}, "type": "video", "url": "https://www.youtube.com/watch?v=nDvrAyj9x0o"}], "tracks":[{"title":"Foxxo & Friends", "purchase_url":"/purchase", "cover_image": {"src":"/test.png"}, "id":123456, "url":"/test.mp3"}]}
```
/artists/(ID)/stream
--
```
[{"title": "test", "id": 123456, "facebook_id":"122102047148149148", "description": "testing video's :>", "comment_count": 1, "like_count": 1, "liked": 0, "comments": [{"id": 1234567, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "testing comments"}], "cover_image": {"src": "/test.png", "height": 100}, "artist":{"artist_name": "zilch", "id": 123456}, "type": "video", "url": "https://www.youtube.com/watch?v=nDvrAyj9x0o"}]
```
/artists/(ID)/top_fans
--
```
[{"id":"12345", "name":"Retrofoxxo", "like_count": 1, "comment_count": 1, "upload_count": 1, "last_name":"test", "facebook_id":"122102047148149148"}]
```
/updates/(ID)/comments
--
```
{"id": 12345637, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "Post comments test"}
```
/users/trending
--
```
[{"id":"12345", "name":"Retrofoxxo", "like_count": 1, "comment_count": 1, "upload_count": 1, "last_name":"test", "facebook_id":"122102047148149148"}]
```
/users/(ID or Guest)/stream
--
```
[{"title": "test", "id": 123456, "facebook_id":"122102047148149148", "description": "testing video's :>", "comment_count": 1, "like_count": 1, "liked": 0, "comments": [{"id": 1234567, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "testing comments"}], "cover_image": {"src": "/test.png", "height": 100}, "artist":{"artist_name": "zilch", "id": 123456}, "type": "video", "url": "https://www.youtube.com/watch?v=nDvrAyj9x0o"}]
```
/users/(ID or Guest)/discover
--
```
[{"id":"12345", "artist_name":"Retrofoxxo", "collected": 0, "image": {"url": "/test.png", "status": "completed"}, "artist_name":"Retrofoxxo"}]
```
/users/(ID)/collected
--
```
[{"id":"12345", "facebook_id":"122102047148149148", "collected": 1, "image": {"url": "/test.png", "status": "completed"}, "artist_name":"Retrofoxxo"}]
```
/users/(ID)/friends
--
```
[{"id":"12345", "name":"Retrofoxxo", "like_count": 1, "comment_count": 1, "upload_count": 1, "last_name":"test", "facebook_id":"122102047148149148"}]
```
/users/(ID)/likes
--
```
[{"title": "test", "id": 123456, "facebook_id":"122102047148149148", "description": "testing video's :>", "comment_count": 1, "like_count": 1, "liked": 0, "comments": [{"id": 1234567, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "testing comments"}], "cover_image": {"src": "/test.png", "height": 100}, "artist":{"artist_name": "zilch", "id": 123456}, "type": "video", "url": "https://www.youtube.com/watch?v=nDvrAyj9x0o"}]
```
/users/(ID)/s3config
--
```
{"url":"/upload", "artist_id":12345, "data":{"id":12345}, "status":"ok"}
```
/users/(ID or Guest)/artists/(ID)/similar
--
```
[{"id":"12345", "artist_name":"Retrofoxxo", "collected": 1, "image": {"url": "/test.png", "status": "completed"}}]
```