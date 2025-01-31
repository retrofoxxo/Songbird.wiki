This is what handles post feeds like what's new  
  
Sample Response  
--
```
[{"id": 123456, "facebook_id":"122102047148149148", "description": "testing video's :>", "comment_count": 1, "like_count": 1, "liked": 0, "comments": [{"id": 1234567, "user": {"id": 12345, "facebook_id": "122102047148149148", "name": "Retrofoxxo", "last_name": "test"}, "comment": "testing comments"}], "cover_image": {"src": "/test.png", "height": 100}, "artist":{"artist_name": "zilch", "id": 123456}, "type": "video", "url": "https://www.youtube.com/watch?v=nDvrAyj9x0o"}]
```
Explanation of values
--
Main  
|Value|Explanation|
|-|-|
|ID (main)|This is what contains the post ID used when linking to the post and whenever interacting with the post|
|Description|Post Description shown on the stream response|
|(type)_count|Count for that specific item|
|Liked|If the user has liked that post or not|
|Type|Post Type, valid values are Video, Audio, Image|
|Url|Media URL|
  
Cover_Image
|Value|Explanation|
|-|-|
|src|Image Source/Url|
|height|Incorrect, need fix|
  
Comment  
|Value|Explanation|
|-|-|
|ID|Comment ID|
|Comment|Comment text|
  
User
|Value|Explanation|
|-|-|
|ID|ID Of profile|
|facebook_id|User's Facebook ID, also used when fetching profile picture|
|name|User's Name|
|last_name|User's Last Name|
  
Artist
|Value|Explanation|
|-|-|
|Name|Artist Name|
|ID|Artist ID|