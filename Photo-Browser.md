# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 2. Photo Browser**

1. [개발 환경 구축](#systems)
1. [미디어 컨텐츠 API 시작하기(Image)](#mediacontent)
1. [Exif 이란?](#exif)
1. [Model 구현](#model)
1. [Photo Browser EFL](#efl)
1. [빌드 및 실행](#build)

## <a name="systems"></a> 개발 환경 구축  
Tizen Native App을 개발하기 위해 가장 먼저 해야 할 일은 [Tizen SDK](https://developer.tizen.org/)를 download 받아 설치하여 개발 환경을 구축하는 것이다.  
* 참고 : [Tizen Native Applicaiton 개발 가이드](https://developer.tizen.org/sites/default/files/documentation/guide_to_developing_tizen_native_application_ko_1.pdf)  

## <a name="structure"></a>C++ 을 사용하여 기본 App 구조 만들기
Tizen Native App을 만들기 위해  
App 구조는 MVC(Model, View, Controller) 구조이다.  

## <a name="mediacontent"></a> 타이젠 미디어 컨텐츠 API란?

> 타이젠 미디어 컨텐츠에 대한 내용은 [3D Audio Manager : 미디어 컨텐츠](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#mediacontent)를 참고한다.

* [Tizen Reference : Media Information](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__CONTENT__MEDIA__INFO__MODULE.html)    
* [Tizen Reference : Image Metadata](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__CONTENT__MEDIA__IMAGE__MODULE.html)  
* [Tizen Reference : Video Metadata](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__CONTENT__MEDIA__VIDEO__META__MODULE.html)  
* [Tizen Reference : Audio Metadata](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__CONTENT__MEDIA__AUDIO__META__MODULE.html)

#### Metadata 가져오기  


```c++
bool MediaContent::media_cb(media_info_h media, void *user_data)
{
	char* media_display_name = NULL;
	char* media_file_path = NULL;
	char* media_thumbnail_file_path = NULL;

	media_info_get_display_name(media, &media_display_name);
	media_info_get_file_path(media, &media_file_path);
	media_info_get_thumbnail_path(media, &media_thumbnail_file_path);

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
	if(media_thumbnail_file_path)
	{
		Item.thumbnail_path = media_thumbnail_file_path;
		free(media_thumbnail_file_path);
	}

	image_meta_h image = NULL;
	media_info_get_image(media, &image);
	if(image)
	{
		image_meta_get_width(image, &Item.width);
		image_meta_get_height(image, &Item.height);
	}
	video_meta_h video = NULL;
	media_info_get_video(media, &video);
	if(video)
	{
		video_meta_get_width(video, &Item.width);
		video_meta_get_height(video, &Item.height);
		video_meta_get_duration(video, &Item.duration);
		video_meta_get_bit_rate(video, &Item.video_bitrate);
	}
	audio_meta_h audio = NULL;
	media_info_get_audio(media, &audio);
	if(audio)
	{
		audio_meta_get_channel(audio, &Item.audio_channel);
		audio_meta_get_bit_rate(audio, &Item.audio_bitrate);
		audio_meta_get_bitpersample(audio, &Item.audio_sample);
	}
	std::vector<MediaContentItem>* itemlist = (std::vector<MediaContentItem>*)user_data;
	itemlist->push_back(Item);

	return true;
}
```
| Function | Description |
| -------- | ----------- |
| media_info_get_display_name() | 컨텐츠의 파일 명을 가져온다 |
| media_info_get_file_path() | 컨텐츠의 파일 주소를 가져온다 |
| media_info_get_thunbnail_path() | 컨텐츠의 썸네일 파일 주소를 가져온다 |
| media_info_get_image() | 주어진 이미지 핸들러에서 이미지 메타데이터 핸들러로 가져온다 |
| image_meta_get_width() | 이미지의 너비를 가져온다 |
| image_meta_get_height() | 이미지의 높이를 가져온다 |
| media_info_get_video() | 주어진 동영상 핸들러에서 동영상 메타데이터 핸들러로 가져온다 |
| video_meta_get_width() | 동영상의 너비를 가져온다 |
| video_meta_get_height() | 동영상의 높이를 가져온다 |
| video_meta_get_duration() | 동영상의 길이를 가져온다 |
| video_meta_get_bit_rate() | 동영상의 비트 전송률을 가져온다 |
| media_info_get_audio() | 주어진 오디오 핸들러에서 오디오 메타데이터 핸들러로 가져온다 |
| audio_meta_get_channel() | 오디오의 채널을 가져온다 |
| audio_meta_get_bit_rate() | 오디오의 비트 전송률을 가져온다 |
| audio_meta_get_bitpersample() | 오디오의 샘플 당 비트를 가져온다 |

* ```media_info_h media``` : : itemlist에 있는 컨텐츠 handler
* ```MediaContentItem Item``` : 미디어 컨텐츠의 파일 명과 주소를 저장할 구조체  

## <a name="exif"></a> Exif 란?

* 자세한 내용은 [LibExif Library References](http://libexif.sourceforge.net/) 를 참고한다.

#### 1.JPEG 파일의 Exif 정보 조작에 대한 메소드와 인터페이스를 제공한다. 파일이 변경되더라도 메타데이터를 보존한다.
#### 2.EXIF의 메타데이터 : 카메라 제조사, 카메라 모델, 회전 방향, 날짜와 시간 정보, ISO, GPS 정보 등
#### 3. 주요기능 :
2. Loading the Exif data : JPEG 파일로부터 Exif 정보 검색, 썸네일 이미지 검색<br>
2. Adding Exif data : Exif 정보 저장<br>
2. Updating the Exif data : Exif 정보 수정 및 저장<br>
2. Copying the Exif data : 다른 JPEG 파일로 Exif 정보 복사



| Interfaces | Description |
| ---------- | ----------- |
| _ExifManagerObject_ | Tizen 플랫폼 위에서 나타나는 인터페이스.<br>exif객체를 이용하여 JPEG파일에 있는 Exif data 접근 가능|
| _ExifManager_ | _ExifInformation_ 객체를 검색하고, Exif data를 JPEG 파일에 저장<br> ```getExifInfo``` : _ExifInformation_ 객체를 가져와서 수정 가능<br> ```saveExifInfo``` : Exif data를 저장<br> ```getThumbnail``` : JPEG파일의 Thumbnail을 가져옴 |
| _ExifInit_ | _ExifInformation_ 속성에 대한 상세한 정보가 담긴 Dictionary |
| _ExifInformation_ | Exif tag에 대한 정보 |
| _ExifInformationSuccessCallback_ | _ExifInformation_에 대한 접근이 성공했음을 알림<br>```Exif.getExifInfo()```에서 사용 |
| _ExifThumbnailSuccessCallback_ | _ExifThumbnail_에 대한 접근이 성공했음을 알림<br>```Exif.getThumbnail()```에서 사용 |


#### Primary Data Structures
| 항목 | Description |
| ---- | ----------- |
| ExifLoader | file이나 memory 에서 불러진 파일의 상태 |
| ExifData | 이미지 파일에 담긴 Exif data |
| ExifContent | 하나의 IFD에 담긴 모든 Exif 태그 |
| ExifEntry | 하나의 태그에 담긴 데이터 |
| ExifMnoteData | MakerNote 태그에 있는 모든 data |
| ExifLog | Log 상태 정보 |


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

```c++
void EXIF::clear_contents_entries()
{
	for(unsigned int c = 0; c < m_contents.size(); ++c)
	{
		for(unsigned int e = 0; e < m_contents[c].entries.size(); ++e)
		{
			;
	//		exif_entry_unref(m_contents[c].entries[e]);
		}
		m_contents[c].entries.clear();
	//	exif_content_unref(m_contents[c].content);
	}
	m_contents.clear();
}
```
| Function | Description |
| -------- | ----------- |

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

```c++
void EXIF::build_contents_entries()
{
	exif_data_foreach_content(m_data, foreach_content_cb, (void*)this);
}
```
| Function | Description |
| -------- | ----------- |

```c++
void EXIF::foreach_content(ExifContent* content)
{
	m_contents.push_back(ExifC(content));
	exif_content_foreach_entry(content, foreach_entry_cb, (void*)this);

}
```
| Function | Description |
| -------- | ----------- |

```c++
void EXIF::foreach_entry(ExifEntry* entry)
{
	m_contents.back().entries.push_back(entry);
}
```
| Function | Description |
| -------- | ----------- |

```c++
void EXIF::foreach_content_cb(ExifContent* content, void* data)
{
	EXIF* exif = (EXIF*)data;
	exif->foreach_content(content);
}
```
| Function | Description |
| -------- | ----------- |

```c++
void EXIF::foreach_entry_cb(ExifEntry* entry, void* data)
{
	EXIF* exif = (EXIF*)data;
	exif->foreach_entry(entry);
}
```
| Function | Description |
| -------- | ----------- |




## <a name="efl"></a> Photo Browser EFL

![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/photo-genlist_page.png)
![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/photo-create_exif_page.png)
![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/photo-exif.png)
![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/photo-slideshow_page.png)


## <a name="build"></a> 빌드 및 실행

> [tizen-multimedia-apps/phtobrowser](https://github.com/hereforu/tizen-multimedia-apps/tree/master/photobrowser)

1. git을 이용하여 tizen-multimedia-apps/phtobrowser 다운로드  
1. tizen sdk에서 tizen project 생성  
1. 다운로드한 폴더를 import  
 :exclamation: ```.project``` 파일이 없어서 import가 되지 않는다면 기본 템플릿을 생성 후 소스코드 추가  
1. App 실행  

