# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 2. Photo Browser**

1. [PhotoBrowser Application 개요](#brief)
1. [화면 구성](#views)
1. [libExif 활용](#exif)
1. [Model](#model)

## <a name="brief"></a> PhotoBrowser Application 개요

PhotoBrowser Application은 단말에 저장되어 있는 JPEG사진 중 하나를 선택하면
사진에 포함되어 있는 EXIF 정보를 분석하여 보여주는 Application이다. 만일 EXIF가 사진에 포함되어 있지 않다면 EXIF Data block을 생성하여 사진에 삽입하는 기능과 Slide Show 기능 또한 제공한다. 

개발자는 PhotoBrowser Application을 통해 Tizen Native 개발 환경에서 LibExif의 활용 예를 확인할 수 있다.

## <a name="views"></a> 화면 구성

* ImageListView: 사진 파일 선택 화면

> [ImageListView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/imagelistview.h)
> [ImageListView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/imagelistview.cpp)

* InfoView: 선택한 사진 파일 EXIF 정보 제공 화면

> [InfoView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/infoview.h)
> [InfoView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/infoview.cpp)


* ImageView: Slide Show 화면

> [ImageView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/imageview.h)
> [ImageView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/imageview.cpp)

ImageListView 화면에서 사진을 선택하고 Exif가 사진속에 포함되어 있다면 InfoView로 바로 진행하고, 그렇지 않다면 새로운 Exif를 생성할 것인지 물어본다. 사용자가 OK를 선택하면 InfoView로 전환해 새롭게 생성된 Exif 정보를 보여준다.

![photo_views](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/exif_views.png)

## <a name="exif"></a> [libExif 활용](http://libexif.sourceforge.net/)

* EXIF의 메타데이터 : 카메라 제조사, 카메라 모델, 회전 방향, 날짜와 시간 정보, ISO, GPS 정보 등 다양한 정보를 담고 있다. 또한 디바이스 제조사에 따른 전용 정보를 담을 수 있는 MakerNote 영역도 별도로 정의되어 있다. 

* libExif는 Image로부터 Exif 정보를 읽고 쓰는 기능을 제공하는 Open source library 이다. Tizen Platform은 개발자에게 익숙한 libExif를 노출하여 Exif 관련 기능을 쉽게 구현할 수 있도록 하고 있다.  

* Primary Data Structures

> <img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/exif_primary_ds.png" width="50%">

>
| 항목 | Description |
| ---- | ----------- |
| ExifLoader | file이나 memory 에서 불러진 파일의 상태 |
| ExifData | 이미지 파일에 담긴 Exif data |
| ExifContent | 하나의 IFD에 담긴 모든 Exif 태그 |
| ExifEntry | 하나의 태그에 담긴 데이터 |
| ExifMnoteData | MakerNote 태그에 있는 모든 data |
| ExifLog | Log 상태 정보 |


* 주요기능 

>* Loading the Exif data : JPEG 파일로부터 Exif 정보 검색, 썸네일 이미지 검색<br>

>* Adding Exif data : Exif 정보 저장<br>

>* Updating the Exif data : Exif 정보 수정 및 저장<br>

>* Copying the Exif data : 다른 JPEG 파일로 Exif 정보 복사

>
| Interfaces | Description |
| ---------- | ----------- |
| _ExifManagerObject_ | Tizen 플랫폼 위에서 나타나는 인터페이스.<br>exif객체를 이용하여 JPEG파일에 있는 Exif data 접근 가능|
| _ExifManager_ | _ExifInformation_ 객체를 검색하고, Exif data를 JPEG 파일에 저장<br> ```getExifInfo``` : _ExifInformation_ 객체를 가져와서 수정 가능<br> ```saveExifInfo``` : Exif data를 저장<br> ```getThumbnail``` : JPEG파일의 Thumbnail을 가져옴 |
| _ExifInit_ | _ExifInformation_ 속성에 대한 상세한 정보가 담긴 Dictionary |
| _ExifInformation_ | Exif tag에 대한 정보 |
| _ExifInformationSuccessCallback_ | _ExifInformation_에 대한 접근이 성공했음을 알림<br>```Exif.getExifInfo()```에서 사용 |
| _ExifThumbnailSuccessCallback_ | _ExifThumbnail_에 대한 접근이 성공했음을 알림<br>```Exif.getThumbnail()```에서 사용 |


* EXIF Class 구현
> libExif를 활용하여 사진으로부터 Exif 정보를 읽고 구조화하여 제공하는 Class

> [exif.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/exif.h)
> [exif.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/exif.cpp)

>* libExif를 사용하기 위해서는 `<libexif/exif-data.h>`를 include 해야 한다.

> ```{.c++}
#include <libexif/exif-data.h>
typedef struct _ExifTag_Value
{
	_ExifTag_Value(const char* _name, const char* _value)
	:name(_name), value(_value)
	{}
	std::string name;
	std::string value;
}ExifTag_Value;
class EXIF
{
public:
	EXIF();
	~EXIF();
	bool Open(const char* imagefilename);
	void Close();
	bool IsOpened();
	unsigned int GetNumTags();
	const char* GetTagName(int index);
	const char* GetValue(int index);
private:	
	...
};
```

>* `EXIF::Open`에서는 Exif가 포함되어 있는 사진 파일에서 Tag와 그 값들을 추출하여 `ExifTag_Value` vector를 구축한다.  

>> ```{.c++}
bool EXIF::Open(const char* imagefilename)
{
	m_data = exif_data_new_from_file(imagefilename);
	if(m_data == NULL)
	{
		dlog_print(DLOG_DEBUG, "EXIF", "there is no exif [%s]", imagefilename);
		return false;
	}
	build_contents_entries();
	build_taglist();
	return true;
}
```
 
>>* `exif_data_new_from_file` 함수를 통해 사진 파일에서 ExifData 구조체를 얻어낸다. ExifData 객체는 이후 ExifContent 구조체를 얻는데 사용되므로 멤버 변수로 관리한다. ExifData를 얻지 못하는 경우는 Exif가 사진 파일에 포함되어 있지 않음을 의미한다.

>>* `build_contents_entries`는 ExifData로부터 ExifContent를 얻고, ExifContent로부터 ExifEntry를 얻어 구조화하는 함수이다. ExifContent와 ExifEntry는 계층적 관계가 있으므로 ExifTagCollection과 같은 구조를 만들어 관리한다.

>> ```{.c++}
typedef struct _ExifTagCollection
{
	_ExifTagCollection(ExifContent* _content)
	:content(_content)
        {}
	ExifContent* content;
	std::vector<ExifEntry*> entries;
}ExifTagCollection;
```

 

## <a name="model"></a> Photo Browser Model 구현

###Model의 역할
1. Media Content의 함수를 호출하여 기기내의 미디어 컨텐츠의 path를 가져온다.
1. 컨텐츠의 path를 View로 전달한다.

###소스코드

#### EXIF

```c++
bool EXIF::Create(const char* imagefilename)
{
//	AppTool::Assert(m_data == NULL);
	m_data = exif_data_new_from_file(imagefilename);
	if(m_data == NULL)
	{
		dlog_print(DLOG_DEBUG, "EXIF", "there is no exif [%s]", imagefilename);
		return false;
	}
	dlog_print(DLOG_DEBUG, "EXIF", "exif_data_new_from_filep m_data[%p]", m_data);
	build_contents_entries();
	build_taglist();
	return true;
}
```
| Function | Description |
| -------- | ----------- |
| exif_data_new_from_file() | 새로운 __Exifdata__를 할당하여 Exif 정보를 파일로부터 불러옴 |

```c++
void EXIF::build_contents_entries()
{
	exif_data_foreach_content(m_data, foreach_content_cb, (void*)this);
}
```

```c++
void EXIF::foreach_content(ExifContent* content)
{
	m_contents.push_back(ExifC(content));
	exif_content_foreach_entry(content, foreach_entry_cb, (void*)this);

}
```
| Function | Description |
| -------- | ----------- |
| exif_data_foreach_content() | 각각의 IFD에 ```foreach_content_cb``` 호출 |
| exif_content_foreach_entry() | 각각의 태그에 ```foreach_entry_cb``` 호출 |


```c++
void EXIF::foreach_content_cb(ExifContent* content, void* data)
{
	EXIF* exif = (EXIF*)data;
	exif->foreach_content(content);
}

```

```c++
void EXIF::foreach_entry_cb(ExifEntry* entry, void* data)
{
	EXIF* exif = (EXIF*)data;
	exif->foreach_entry(entry);
}
```

```c++
void EXIF::build_taglist()
{
	for(unsigned int c = 0; c < m_contents.size(); ++c)
	{
		ExifIfd ifdid = exif_content_get_ifd(m_contents[c].content);
		for(unsigned int e = 0; e < m_contents[c].entries.size(); ++e)
		{
			m_supportedtags.push_back( ExifTagID_Name( m_contents[c].entries[e],
					exif_tag_get_name_in_ifd(m_contents[c].entries[e]->tag, ifdid)
			));
		}
	}
}
```
| Function | Description |
| -------- | ----------- |
| exif_content_get_ifd() | 주어진 컨텐츠를 찾아 IFD를 반환한다 |
| exif_tag_get_name_in_ifd() | 주어진 IFD의 태그 이름을 반환한다 |


