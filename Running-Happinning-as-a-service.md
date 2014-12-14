Starting a service
> forever start -a /home/ubuntu/happinning/happinning/app.js

Stopping a service
> forever stop /home/ubuntu/happinning/happinning/app.js

Checking services ran by Forever
> forever list

List the log files ran by Forever's services
> forever logs

Starting Mongo service
> sudo service mongod start

Stopping mongo service
> sudo service mongod stop

Restart Mongo service
> sudo service mongod restart

Rebooting Happenning server
> sudo reboot

--------------------------------------------------------
API

LOGIN (POST)
http://54.179.16.196:3000/login

("email", mEmail);
("password", md5(mPassword));
("username", mUsername);

LOGIN FB (POST) 
http://54.179.16.196:3000/login

("email", email);
("password", Utils.md5(fbId));
("username", username); // username is not firstName or lastName but "name"
("fbId", fbId);

ADDPIN (POST)
http://54.179.16.196:3000/addPin

var js = {"pinType":1,"location":{"type":"Point","locality":"Bangkok Thailand","subLocality":"จามจุรี 24 floor","coordinates":[100.5309391,13.732464]},"text":"ggg","userId":"543e72b9e7bc519606823385"}

hMap.put("data", js);
hMap.put("thumb", mThumbnailFile) // always has thumbnail
 // image or video
hMap.put("image", mPictureFile);
hMap.put("video", mVideoFile)


GETPINS (maxdistance unit is meter)
http://54.179.16.196:3000/getPins?latitude=13.7324541&longitude=100.5309073&maxdistance=100000&userId=543e72b9e7bc519606823385

GETPINS USER (uid is userId from posted)
http://54.179.16.196:3000/getPins?uid=5416a1ecf219201e7945383b&userId=5487df8f2d5bd36d5aa13a19&page=1&refresh=false

GETPINS SUBLOCALITY
http://54.179.16.196:3000/getPins?sublocality=หมู่บ้านอมรพันธุ์&userId=5487df8f2d5bd36d5aa13a19&page=1&refresh=false

GETPINS LOCALITY
http://54.179.16.196:3000/getPins?locality=Lat Phrao Thailand&userId=5487df8f2d5bd36d5aa13a19&page=1&refresh=false

GETLOCATION (get location in database, query from user has been posted around you)
http://54.179.16.196:3000/getLocation?latitude=13.7324541&longitude=100.5309073 

GETPINDETAIL
http://54.179.16.196:3000/getPin?pinID=%s&userId=%s

GET COMMENTS
http://54.179.16.196:3000/getComments?pinID=%s

ADD COMMENT (POST)
http://54.179.16.196:3000/addComment

JSONObject jsComment = new JSONObject();
jsComment.put("userId", Shared.getUserId(this));
jsComment.put("comment", edtableComment.toString());
HashMap<String, Object> hMap = new HashMap<String, Object>();
hMap.put("pinID", pinID);
hMap.put("data", jsComment);

LIKE (POST)
http://54.179.16.196:3000/like

JSONObject jsLike = new JSONObject();
jsLike.put("userId", Shared.getUserId(this));
jsLike.put("like", 1);
HashMap<String, Object> hMap = new HashMap<String, Object>();
hMap.put("pinID", pinID);
hMap.put("data", jsLike);