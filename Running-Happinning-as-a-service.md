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