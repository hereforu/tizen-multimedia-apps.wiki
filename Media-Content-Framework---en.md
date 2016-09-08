Tizen uses Media Content to allow access to multimedia content stored in the device. The three demo Apps planned for implementation all use multimedia content, hence we explain Media Content first.

### Introduction
The Media Content API is responsible for providing multimedia features in Tizen, which manages meta data for images, audio, and video through Content Database. This API also provides features to manage this database.

We use the Media Content API in our app: [Tizen Multimedia Native App](https://github.com/hereforu/tizen-multimedia-apps).

![](https://developer.tizen.org/sites/default/files/dev_guide/org.tizen.guides/images/content.png)

:exclamation: A link has to be established to access data from the database. Once the link is no longer necessary, this link is released.

The following content modules are used in our apps:
- Media content: Link to DB is established and released. Callback functions to notify update are provided.
- Media information: Detailed information on media content is provided through this module.
- Filter: Search filters are created and deleted to find specific media.



>Refer to [Tizen API Reference] for details: (https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__MEDIA__CONTENT__MODULE.html).


***
### Previlege Requirement
The file ```tizen-manifest.xml``` needs to be modified for privilege.  

```xml
<privileges>
   <!--To insert content-->
   <privilege>http://tizen.org/privilege/content.write</privilege>
   <!--To access a storage to insert content-->
   <privilege>http://tizen.org/privilege/mediastorage</privilege>
</privileges>
``` 

### Sample usages

> [mediacontentcontroller.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/mediacontentcontroller.h)
> [mediacontentcontroller.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/common/mediacontentcontroller.cpp)

#### Database Connection

```c++
bool MediaContent::ConnectDB()
{
	int ret = MEDIA_CONTENT_ERROR_NONE;
	if((ret=media_content_connect()) != MEDIA_CONTENT_ERROR_NONE)
	{
            return false;
	}	
	//register db update callback
	if((ret = media_content_set_db_updated_cb(_noti_cb, NULL)) != MEDIA_CONTENT_ERROR_NONE)
	{
           media_content_disconnect();
	   return false;
	}
        return true;
}
```
| Function | Description |
|------|-------------|
| media_content_connect() | Media DB is connected. | 
| media_content_set_db_updated_cb() | Callback function is called to get notified for media DB update. |

#### Database Disconnected
```c++
void MediaContent::DisconnectDB()
{
        media_content_unset_db_updated_cb();
        media_content_disconnect();	
}
```
| Function| Description |
|------|-------------|
| media_content_unset_db_updated_cb() | Callback function is called to stop receiving notifications for media DB updates. |
| media_content_disconnect() | The media DB is disconnected. | 
 
***
  
#### Fetching Media Item

```c++
typedef struct _MediaContentItem
{
	std::string path;
	std::string name;
}MediaContentItem;   
```
```c++
typedef struct _MediaContentParam
{
	_MediaContentParam()
	:mediatype(MC_ALL_TYPE), order_keyword(MEDIA_DISPLAY_NAME), isASC(true)
	{
	}
	unsigned int mediatype;
	std::string order_keyword;
	bool isASC;
}MediaContentParam;
```

* ```const MediaContentParam param``` : specifies conditions for searching media.   
* ```std::vector<MediaContentItem> itemlist``` : Vector struct to store content that meet specified conditions (```param```) (C.F. : [C++ STL Vector](http://www.cplusplus.com/reference/vector/vector/))

```c++
void MediaContent::GetItem(const MediaContentParam& param, std::vector<MediaContentItem>* itemlist)
{
	filter_h filter = NULL;
	try
	{
		filter = createfilter(param);
		getitemlist(filter, itemlist);
		destroyfilter(filter);
	}
	catch(const std::runtime_error& e)
	{
		destroyfilter(filter);
	}
}
```
| Function | Description |
|------|-------------|
| createfilter() | A filter is created according to the specified paramaters. |
| getitemlist() | Item list is returned for content that pass through the given filter. | 
| destroyfilter() | The specified filter is deleted. |

***

#### Filter Creation
```c++
filter_h MediaContent::createfilter(const MediaContentParam& param)
{
	filter_h filter = NULL;
	int ret = MEDIA_CONTENT_ERROR_NONE;
	if((ret = media_filter_create(&filter)) != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to create filter with code:")+to_string<int>(ret));
	}

	media_content_collation_e collate_type = MEDIA_CONTENT_COLLATE_NOCASE;
	std::string condition = createcondition(param.mediatype);
	if((ret = media_filter_set_condition(filter, condition.c_str(), collate_type)) != MEDIA_CONTENT_ERROR_NONE)
	{
		media_filter_destroy(filter);
		throw std::runtime_error(std::string("fail to set condition to the filter with code:")+to_string<int>(ret));
	}

	media_content_order_e order_type = (param.isASC)? MEDIA_CONTENT_ORDER_ASC:MEDIA_CONTENT_ORDER_DESC;
	if((ret = media_filter_set_order(filter, order_type, param.order_keyword.c_str(), collate_type)) != MEDIA_CONTENT_ERROR_NONE)
	{
		media_filter_destroy(filter);
		throw std::runtime_error(std::string("fail to set order type to the filter with code:")+to_string<int>(ret));
	}

	return filter;
}
```
| Function | Description |
|------|-------------|
| media_filter_create() | Media search filter is created. |
| createcondition() | A String object for the specified parameters is created. | 
| media_filter_set_condition() | Conditions for the specified filter are specified. |
| media_filter_set_order() | The order in which filters are applied is specified. |

#### Filter Deletion
```c++
void MediaContent::destroyfilter(filter_h& filter)
{
	if(filter)
	{
		media_filter_destroy(filter);
		filter = NULL;
	}
}
```
| Function | Description |
|------|-------------|
| media_filter_destroy() | The specified filter is destroyed. | 

```c++
bool MediaContent::media_cb(media_info_h media, void *user_data)
{
	char* media_display_name = NULL;
	char* media_file_path = NULL;

	media_info_get_display_name(media, &media_display_name);
	media_info_get_file_path(media, &media_file_path);

	MediaContentItem Item;
	if(media_display_name)
	{
		Item.name = media_display_name;
		free(media_display_name);
	}
	if(media_file_path)
	{
		Item.path = media_file_path;
		free(media_file_path);
	}

	std::vector<MediaContentItem>* itemlist = (std::vector<MediaContentItem>*)user_data;
	itemlist->push_back(Item);

	return true;
}
```
| Function | Description |
|------|-------------|
| media_info_get_display_name() | File name of the specified content is fetched. |
| media_info_get_file_path() | The file path to the content is fetched. | 

* ```media_info_h media``` : Content handler for items listed in the itemlist
* ```MediaContentItem Item``` : Struct storing media file name and path


```c++
void MediaContent::getitemlist(filter_h filter, std::vector<MediaContentItem>* itemlist)
{
	int ret;
	/*
	 * media_info_foreach_media_from_db function is synchronous, and it blocks until the callback has been called for all items or the callback returns false.
	 */
	if((ret = media_info_foreach_media_from_db(filter, media_cb, (void*)itemlist)) != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to media_info_foreach_media_from_db with code:")+to_string<int>(ret));
	}
}
```
| Function | Description |
|------|-------------|
| media_info_foreach_media_from_db() | Content items that meet the specified filter are collected and put to an itemlist.


> This generates the conditions for files to fetch. In the example, the conditions are media types, such as image, video, sound, and music.

```c++
std::string MediaContent::createcondition(unsigned int mediatype)
{
	bool addor = false;
	std::string condition("");
	if(mediatype & MC_IMAGE_TYPE)
	{
		condition += MAKE_MEDIATYPE_STRING(addor, MEDIA_CONTENT_TYPE_IMAGE);
		addor = true;
	}
	if(mediatype & MC_VIDEO_TYPE)
	{
		condition += MAKE_MEDIATYPE_STRING(addor, MEDIA_CONTENT_TYPE_VIDEO);
		addor = true;
	}
	if(mediatype & MC_SOUND_TYPE)
	{
		condition += MAKE_MEDIATYPE_STRING(addor, MEDIA_CONTENT_TYPE_SOUND);
		addor = true;
	}
	if(mediatype & MC_MUSIC_TYPE)
	{
		condition += MAKE_MEDIATYPE_STRING(addor, MEDIA_CONTENT_TYPE_MUSIC);
		addor = true;
	}
	return condition;
}
```
