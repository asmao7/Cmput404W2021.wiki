# REST API Endpoints
Adapted From: [https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org) which is licensed under the [CC-BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/deed.en_US)
## Author
* URL: /author/{AUTHOR_ID}/
  * GET: retrieve their profile
  * POST: update profile
* Example JSON Format:
```
      {
          "type":"author",
          # ID of the Author
          "id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
          # the home host of the author`
          "host":"socialdistributionproject.herokuapp.com",
          # the display name of the author
          "displayName":"Lara Croft",
          # url to the authors profile
          "url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
          # HATEOS url for Github API
          "github": "http://github.com/laracroft"
      }
```
* URL: /authors/
  * GET: retrieve all author profiles on the server
* Must send basic auth credentials for a user that has been given server permissions
* Example JSON format:
```
  {
      authors:[
          {
              # an author in JSON
          },
          {
              # another author in JSON
          }
      ]
  }
```

## Followers
* URL: /author/{AUTHOR_ID}/followers/
  * GET: get a list of authors who are their followers
* URL: /author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}/
  * DELETE: remove a follower
  * PUT: Add a follower (must be authenticated)
  * GET: check if follower
* Example: GET https://socialdistributionproject.herokuapp.com/author/{AUTHOR_ID}/followers/
```
      {
          "type": "followers",      
          "items":[
              {
                  "type":"author",
                  "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
                  "url":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
                  "host":"socialdistributionproject.herokuapp.com",
                  "displayName":"Greg Johnson",
                  "github": "http://github.com/gjohnson"
              },
              {
                  "type":"author",
                  "id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                  "host":"socialdistributionproject.herokuapp.com",
                  "displayName":"Lara Croft",
                  "url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                  "github": "http://github.com/laracroft"
              }
          ]
      }
```
   
## FriendRequest
* This allows someone to follow you, so you can send them your posts.
* Sent to inbox
* Example JSON format:
```
      {
          "type": "Follow",      
          "summary":"Greg wants to follow Lara",
          "actor":{
              "type":"author",
              "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
              "url":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
              "host":"socialdistributionproject.herokuapp.com",
              "displayName":"Greg Johnson",
              "github": "http://github.com/gjohnson"
          },
          "object":{
              "type":"author",
              # ID of the Author
              "id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
              # the home host of the author
              "host":"socialdistributionproject.herokuapp.com",
              # the display name of the author
              "displayName":"Lara Croft",
              # url to the authors profile
              "url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
              # HATEOS url for Github API
              "github": "http://github.com/laracroft"
          }
      }
```

## Post    
* URL: /author/{AUTHOR_ID}/posts/{POST_ID}/
  * GET get the public post
  * POST update the post (must be authenticated)
  * DELETE remove the post
  * PUT create a post with that post_id
* Creation URL: /author/{AUTHOR_ID}/posts/
  * GET get recent posts of author (paginated)
  * POST create a new post but generate a post_id
* Be aware that Posts can be images that need base64 decoding.
* posts can also hyperlink to images that are public
* Example JSON Format:
```
      {
          "type":"post",
          # title of a post
          "title":"A post title about a post about web dev",
          # id of the post
          "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/"
          # where did you get this post from?
          "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
          # where is it actually from
          "origin":"http://whereitcamefrom.com/posts/zzzzz",
          # a brief description of the post
          "description":"This post discusses stuff -- brief",
          # The content type of the post
          # assume either
          # text/markdown -- common mark
          # text/plain -- UTF-8
          # application/base64
          # image/png;base64 # this is an embedded png -- images are POSTS. So you might have a user make 2 posts if a post includes an image!
          # image/jpeg;base64 # this is an embedded jpeg
          # for HTML you will want to strip tags before displaying
          "contentType":"text/plain",
          "content":"Þā wæs on burgum Bēowulf Scyldinga, lēof lēod-cyning, longe þrāge folcum gefrǣge (fæder ellor hwearf, aldor of earde), oð þæt him eft onwōc hēah Healfdene; hēold þenden lifde, gamol and gūð-rēow, glæde Scyldingas. Þǣm fēower bearn forð-gerīmed in worold wōcun, weoroda rǣswan, Heorogār and Hrōðgār and Hālga til; hȳrde ic, þat Elan cwēn Ongenþēowes wæs Heaðoscilfinges heals-gebedde. Þā wæs Hrōðgāre here-spēd gyfen, wīges weorð-mynd, þæt him his wine-māgas georne hȳrdon, oð þæt sēo geogoð gewēox, mago-driht micel. Him on mōd bearn, þæt heal-reced hātan wolde, medo-ærn micel men gewyrcean, þone yldo bearn ǣfre gefrūnon, and þǣr on innan eall gedǣlan geongum and ealdum, swylc him god sealde, būton folc-scare and feorum gumena. Þā ic wīde gefrægn weorc gebannan manigre mǣgðe geond þisne middan-geard, folc-stede frætwan. Him on fyrste gelomp ǣdre mid yldum, þæt hit wearð eal gearo, heal-ærna mǣst; scōp him Heort naman, sē þe his wordes geweald wīde hæfde. Hē bēot ne ālēh, bēagas dǣlde, sinc æt symle. Sele hlīfade hēah and horn-gēap: heaðo-wylma bād, lāðan līges; ne wæs hit lenge þā gēn þæt se ecg-hete āðum-swerian 85 æfter wæl-nīðe wæcnan scolde. Þā se ellen-gǣst earfoðlīce þrāge geþolode, sē þe in þȳstrum bād, þæt hē dōgora gehwām drēam gehȳrde hlūdne in healle; þǣr wæs hearpan swēg, swutol sang scopes. Sægde sē þe cūðe frum-sceaft fīra feorran reccan",
          # the author has an ID where by authors can be disambiguated
          "author":{
                  "type":"author",
          	# ID of the Author
          	"id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
          	# the home host of the author
          	"host":"socialdistributionproject.herokuapp.com",
          	# the display name of the author
          	"displayName":"Lara Croft",
          	# url to the authors profile
          	"url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
          	# HATEOS url for Github API
          	"github": "http://github.com/laracroft"
          },
          # categories this post fits into (a list of strings
          "categories":["web","tutorial"],
          # comments about the post
          # return a maximum number of comments
          # total number of comments for this post
          "count": 1023,
          # page size
          "size": 50,
          # the first page of comments
          "comments":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/comments/"
          # You should return ~ 5 comments per post.
          # should be sorted newest(first) to oldest(last)
          "comments":[
              {
                   "type":"comment",
                   "author":{
                       "type":"author",
                       # ID of the Author (UUID)
                       "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
                       # url to the authors information
                       "url":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
                   	 "host":"socialdistributionproject.herokuapp.com",
                   	 "displayName":"Greg Johnson",
                   	 # HATEOS url for Github API
                   	 "github": "http://github.com/gjohnson"
                   },
                   "comment":"Sick Olde English",
                   "contentType":"text/markdown",
                   # ISO 8601 TIMESTAMP
                   "published":"2015-03-09T13:07:04+00:00",
                   # ID of the Comment (UUID)
                   "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/comments/defaf956-a88a-4d97-a0c0-6613b168d0a8/",
              }
          ]
          # ISO 8601 TIMESTAMP
          "published":"2015-03-09T13:07:04+00:00",
          # visibility ["PUBLIC","FRIENDS"]
          "visibility":"PUBLIC",
          # for visibility PUBLIC means it is open to the wild web
          # FRIENDS means if we're direct friends I can see the post
          # FRIENDS should've already been sent the post so they don't need this
          "unlisted":false
          # unlisted means it is public if you know the post name -- use this for images, it's so images don't show up in timelines
      }
```
* URL: /posts/
  * GET: retrieve all posts on the server (public and private)
* Must send basic auth credentials for a user that has been given server permissions
* Example JSON format:
```
  {
      posts:[
          {
              # a post in JSON
          },
          {
              # another post in JSON
          }
      ]
  }
```

## Comments
* URL: /author/{author_id}/posts/{post_id}/comments/
  * GET get comments of the post
  * POST if you post an object of "type":"comment", it will add your comment to the post
* paginated
* example comment:
```
      {
          "type":"comment",
      	  "author":{
              "type":"author",
      	      # ID of the Author (UUID)
              "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
              # url to the authors information
              "url":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
      	      "host":"socialdistributionproject.herokuapp.com",
      	      "displayName":"Greg Johnson",
      	      # HATEOS url for Github API
      	      "github": "http://github.com/gjohnson"
          }
          "comment":"Sick Olde English",
          "contentType":"text/markdown",
          # ISO 8601 TIMESTAMP
          "published":"2015-03-09T13:07:04+00:00",
          # ID of the Comment (UUID)
          "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/comments/defaf956-a88a-4d97-a0c0-6613b168d0a8/",
      }
```

## Likes
* You can like posts and comments
* Send them to the inbox
* URL: /author/{author_id}/inbox/
  * POST: send a like object to {author_id}
* URL: /author/{author_id}/posts/{post_id}/likes/
  * GET a list of likes from other authors on author_id's post post_id
* URL: /author/{author_id}/posts/{post_id}/comments/{comment_id}/likes/
  * GET a list of likes from other authors on author_id's post post_id comment comment_id
* Example like object:
```
      {
          "@context": "https://www.w3.org/ns/activitystreams",
          "summary": "Lara Croft Likes your post",         
          "type": "Like",
          "author":{
              "type":"author",
              "id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
              "host":"socialdistributionproject.herokuapp.com",
              "displayName":"Lara Croft",
              "url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
              "github":"http://github.com/laracroft"
          },
          "object":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/"
     }
```
## Liked
* URL: /author/{author_id}/liked/
  * GET list what public things author_id liked.
  * It's a list of of likes originating from this author
* Example liked object:
```
      {
          "type":"liked",
          "items":[
              {
                  "@context": "https://www.w3.org/ns/activitystreams",
                  "summary": "Lara Croft Likes your post",         
                  "type": "Like",
                  "author":{
                      "type":"author",
                      "id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                      "host":"socialdistributionproject.herokuapp.com",
                      "displayName":"Lara Croft",
                      "url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                      "github":"http://github.com/laracroft"
                  },
                  "object":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/"
              }
          ]
      }
```

## Inbox
* The inbox is all the new posts from who you follow
* URL: /author/{AUTHOR_ID}/inbox/
  * GET: if authenticated get a list of posts sent to {AUTHOR_ID}
  * POST: send a post to the author
    * if the type is "post" then add that post to the author's inbox
    * if the type is "follow" then add that follow is added to the author's inbox to approve later
    * if the type is "like" then add that like to the author's inbox
  * DELETE: clear the inbox
* paginated
* Example, retrieving an inbox
```
      {
          "type":"inbox",
          "author":"http://127.0.0.1:5454/author/c1e3db8ccea4541a0f3d7e5c75feb3fb",
          "items":[
              {
                  "type":"post",
                  "title":"A Friendly post title about a post about web dev",
                  "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/posts/9fdd8a92-da45-4361-a8d4-beb5edd7dd87/"
                  "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
                  "origin":"http://whereitcamefrom.com/posts/zzzzz",
                  "description":"This post discusses stuff -- brief",
                  "contentType":"text/plain",
                  "content":"Þā wæs on burgum Bēowulf Scyldinga, lēof lēod-cyning, longe þrāge folcum gefrǣge (fæder ellor hwearf, aldor of earde), oð þæt him eft onwōc hēah Healfdene; hēold þenden lifde, gamol and gūð-rēow, glæde Scyldingas. Þǣm fēower bearn forð-gerīmed in worold wōcun, weoroda rǣswan, Heorogār and Hrōðgār and Hālga til; hȳrde ic, þat Elan cwēn Ongenþēowes wæs Heaðoscilfinges heals-gebedde. Þā wæs Hrōðgāre here-spēd gyfen, wīges weorð-mynd, þæt him his wine-māgas georne hȳrdon, oð þæt sēo geogoð gewēox, mago-driht micel. Him on mōd bearn, þæt heal-reced hātan wolde, medo-ærn micel men gewyrcean, þone yldo bearn ǣfre gefrūnon, and þǣr on innan eall gedǣlan geongum and ealdum, swylc him god sealde, būton folc-scare and feorum gumena. Þā ic wīde gefrægn weorc gebannan manigre mǣgðe geond þisne middan-geard, folc-stede frætwan. Him on fyrste gelomp ǣdre mid yldum, þæt hit wearð eal gearo, heal-ærna mǣst; scōp him Heort naman, sē þe his wordes geweald wīde hæfde. Hē bēot ne ālēh, bēagas dǣlde, sinc æt symle. Sele hlīfade hēah and horn-gēap: heaðo-wylma bād, lāðan līges; ne wæs hit lenge þā gēn þæt se ecg-hete āðum-swerian 85 æfter wæl-nīðe wæcnan scolde. Þā se ellen-gǣst earfoðlīce þrāge geþolode, sē þe in þȳstrum bād, þæt hē dōgora gehwām drēam gehȳrde hlūdne in healle; þǣr wæs hearpan swēg, swutol sang scopes. Sægde sē þe cūðe frum-sceaft fīra feorran reccan",
                  "author":{
                        "type":"author",
                  	"id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                  	"host":"socialdistributionproject.herokuapp.com",
                  	"displayName":"Lara Croft",
                  	"url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                  	"github": "http://github.com/laracroft"
                  },
                  "categories":["web","tutorial"],
                  "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
                  "published":"2015-03-09T13:07:04+00:00",
                  "visibility":"FRIENDS",
                  "unlisted":false
              },
              {
                  "type":"post",
                  "title":"DID YOU READ MY POST YET?",
                  "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/999999983dda1e11db47671c4a3bbd9e"
                  "source":"http://lastplaceigotthisfrom.com/posts/yyyyy",
                  "origin":"http://whereitcamefrom.com/posts/zzzzz",
                  "description":"Whatever",
                  "contentType":"text/plain",
                  "content":"Are you even reading my posts Arjun?",
                  "author":{
                        "type":"author",
                  	"id":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                  	"host":"socialdistributionproject.herokuapp.com",
                  	"displayName":"Lara Croft",
                  	"url":"https://socialdistributionproject.herokuapp.com/author/bc3d3f20-58b4-4fad-8f58-892be8d4b438/",
                  	"github": "http://github.com/laracroft"
                  },
                  "categories":["web","tutorial"],
                  "comments":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments"
                  "published":"2015-03-09T13:07:04+00:00",
                  "visibility":"FRIENDS",
                  "unlisted":false
              }
          ]
      }
```