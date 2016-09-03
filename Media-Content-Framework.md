Tizen에서는 Media Content를 활용하여 기기에 저장되어 있는 Multimedia content에 접근할 수 있다. 개발하고자 하는 3개의 Sample App이 모두 Multimedia content를 활용한 것으로 Media Content 활용 방법을 먼저 소개하고자 한다. 


### 소개

미디어 컨텐츠 API(Media Content API)는 타이젠 컨텐츠 서비스를 위한 기능들을 제공한다.  
Media items(이미지, 오디오 그리고 비디오)에 대한 메타데이터 정보들을 Content Database에서 관리하고, Database를 다루는 기능들을 제공한다.  

우리가 작성한 [Tizen Multimedia Native App](https://github.com/hereforu/tizen-multimedia-apps)에서 기본적으로 사용된다.

![](https://developer.tizen.org/sites/default/files/dev_guide/org.tizen.guides/images/content.png)

:exclamation: Database로부터 정보를 얻기 위해선 우선 연결되어있어야 한다. 연결이 더 이상 필요하지 않을 때, 연결 해제한다.

주로 사용되는 콘텐츠 모듈은 다음과 같다
- Media content : DB 연결 및 해제, 업데이트 알림 콜백 함수 제공
- Media information : 미디어 컨텐츠에 대한 세부 정보 제공
- Filter : 특정한 미디어 컨텐츠를 찾기 위해 필터 생성 및 제거



>자세한 설명은 [타이젠 API Reference](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__MEDIA__CONTENT__MODULE.html)에서 다룬다.


***
### 권한 추가
```tizen-manifest.xml```에 권한을 추가해야한다.  

```xml
<privileges>
   <!--To insert content-->
   <privilege>http://tizen.org/privilege/content.write</privilege>
   <!--To access a storage to insert content-->
   <privilege>http://tizen.org/privilege/mediastorage</privilege>
</privileges>
``` 

### 활용 예

> [mediacontentcontroller.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/mediacontentcontroller.h)
> [mediacontentcontroller.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/common/mediacontentcontroller.cpp)

#### Database 연결

```c++
void MediaContent::ConnectDB()
{
	AppTool::Assert(m_isconnected == false);

	int ret = media_content_connect();
	if(ret != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to connect to the media content DB with code:")+AppTool::ToString<int>(ret));
	}
	m_isconnected = true;
	//register db update callback
	if((ret = media_content_set_db_updated_cb(_noti_cb, NULL)) != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to media_content_set_db_updated_db with code:") + AppTool::ToString<int>(ret));
	}
}
```
| Function | Description |
|------|-------------|
| media_content_connect() | media DB에 연결한다 | 
| media_content_set_db_updated_cb() | media DB의 업데이트 알림을 받기 위해 콜백 함수를 호출한다 |

#### Database 연결 해제
```c++
void MediaContent::DisconnectDB()
{
	AppTool::Assert(m_isconnected == true);

	// deregister db update callback
	int ret = media_content_unset_db_updated_cb();
	if(ret != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to media_content_unset_db_updated_cb with code:")+AppTool::ToString<int>(ret));
	}
	media_content_disconnect();
	m_isconnected = false;
}
```
| Function| Description |
|------|-------------|
| media_content_unset_db_updated_cb() | media DB의 업데이트 알림을 더 이상 받지 않기 위해 콜백 함수를 호출한다 |
| media_content_disconnect() | media DB에 연결을 해제한다 | 
 
***
  
#### Media Item 가져오기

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

* ```const MediaContentParam param``` : 미디어 컨텐츠를 어떤 조건에 의해서 검색해야 하는지 설정한다.   
* ```std::vector<MediaContentItem> itemlist``` : 조건(```param```)에 맞는 컨텐츠를 저장할 벡터 구조체(참조 : [C++ STL Vector](http://www.cplusplus.com/reference/vector/vector/))

```c++
void MediaContent::GetItem(const MediaContentParam& param, std::vector<MediaContentItem>* itemlist)
{
	AppTool::Assert(m_isconnected == true);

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
| createfilter() | param에 따라 filter를 생성한다 |
| getitemlist() | filter에 맞는 컨텐츠를 검색하고 itemlist에 반환한다 | 
| destroyfilter() | filter를 제거한다 |

***

#### Filter 생성하기
```c++
filter_h MediaContent::createfilter(const MediaContentParam& param)
{
	filter_h filter = NULL;
	int ret;
	if((ret = media_filter_create(&filter)) != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to create filter with code:")+AppTool::ToString<int>(ret));
	}

	media_content_collation_e collate_type = MEDIA_CONTENT_COLLATE_NOCASE;
	std::string condition = createcondition(param.mediatype);
	if((ret = media_filter_set_condition(filter, condition.c_str(), collate_type)) != MEDIA_CONTENT_ERROR_NONE)
	{
		media_filter_destroy(filter);
		throw std::runtime_error(std::string("fail to set condition to the filter with code:")+AppTool::ToString<int>(ret));
	}

	media_content_order_e order_type = (param.isASC)? MEDIA_CONTENT_ORDER_ASC:MEDIA_CONTENT_ORDER_DESC;
	if((ret = media_filter_set_order(filter, order_type, param.order_keyword.c_str(), collate_type)) != MEDIA_CONTENT_ERROR_NONE)
	{
		media_filter_destroy(filter);
		throw std::runtime_error(std::string("fail to set order type to the filter with code:")+AppTool::ToString<int>(ret));
	}

	return filter;
}
```
| Function | Description |
|------|-------------|
| media_filter_create() | 필터를 생성한다 |
| createcondition() | param에 해당되는 조건 String을 생성한다 | 
| media_filter_set_condition() | 필터의 조건을 설정한다 |
| media_filter_set_order() | 필터의 정렬 순서를 설정한다 |

#### Filter 제거하기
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
| media_filter_destroy() | filter를 제거한다 | 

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
| media_info_get_display_name() | 컨텐츠의 파일 명을 가져온다 |
| media_info_get_file_path() | 컨텐츠의 파일 주소를 가져온다 | 

* ```media_info_h media``` : itemlist에 있는 컨텐츠 handler
* ```MediaContentItem Item``` : 미디어 컨텐츠의 파일 명과 주소를 저장할 구조체


```c++
void MediaContent::getitemlist(filter_h filter, std::vector<MediaContentItem>* itemlist)
{
	int ret;
	/*
	 * media_info_foreach_media_from_db function is synchronous, and it blocks until the callback has been called for all items or the callback returns false.
	 */
	if((ret = media_info_foreach_media_from_db(filter, media_cb, (void*)itemlist)) != MEDIA_CONTENT_ERROR_NONE)
	{
		throw std::runtime_error(std::string("fail to media_info_foreach_media_from_db with code:")+AppTool::ToString<int>(ret));
	}
}
```
| Function | Description |
|------|-------------|
| media_info_foreach_media_from_db() | 필터에 맞는 컨텐츠를 콜백 함수를 이용하여 itemlist로 만든다 |


> 가져올 파일의 조건을 생성한다. 예제에선 Media Type(이미지, 비디오, 소리, 음악)으로 생성한다.   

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
