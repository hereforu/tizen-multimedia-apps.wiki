# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 1. 3D Audio Manager**

1. [개발 환경 구축](#head0)
1. [C++ 을 사용하여 기본 App 구조 만들기](#head1)
1. [3D Audio Manager 기능 설계](#head3)
1. [미디어 컨텐츠 API 시작하기](#mediacontent)
1. [OpenAL 이란?](#head4)
1. [3D Audio Manager Model 구현](#head5)
1. [3D Audio Manager EFL](#EFL)
1. [빌드 및 실행](#head7)


## <a name="head0"></a>개발 환경 구축
Tizen Native App을 개발하기 위해 가장 먼저 해야 할 일은 [Tizen SDK](https://developer.tizen.org/)를 download 받아 설치하여 개발 환경을 구축하는 것이다.  
* 참고 : [Tizen Native Applicaiton 개발 가이드](https://developer.tizen.org/sites/default/files/documentation/guide_to_developing_tizen_native_application_ko_1.pdf)

## <a name="head1"></a>C++ 을 사용하여 기본 App 구조 만들기
Tizen Native App을 만들기 위해  
App 구조는 MVC(Model, View, Controller) 구조이다.

## <a name="head3"></a>3D Audio Manager 기능 설계

***

#### **Audio Source 선택**
| 항목 | Audio Source 선택 |
| ---- | ----|
| Pre Condition | 1. 3D Audio Manager를 실행하여 새 작업 선택 <br> 2. Source 와 Listener 위치 선택 중 추가 Source 선택 |
| Main Scenario | 1. App은 Device 내 저장되어 있는 Audio 파일이 열거된 Check Box 선택 상자를 보여준다. <br> 2. 사용자는 Check Box 선택을 통해서 복수 개의 Audio 파일을 선택할 수 있다. |
| Alternative<br>Scenario | A.2 Authoring 작업 중 진입한 경우는 기존 선택한 Audio 파일들에 Check 표시를 하여 보여준다. <br> A.3 선택 상자는 취소 버튼을 제공하여 Source 선택을 취소하고 새 작업 취소 또는 이전 상태로 돌아갈 수 있도록 한다. |
| Exception<br>Scenario | E.1 Audio 파일이 없을 경우, Audio 파일 없음 메시지를 보여주고 새 작업 취소 또는 이전 상태로 돌아간다. <br> E.2 사용자가 기존 선택한 Source 포함 5개를 초과하는 파일을 선택하려고 시도하는 경우, 5개 Source까지 지원한다는 메시지와 함께 마지막 파일 선택을 해제한다.|
| Post Condition | 새 작업이 취소되거나 복수개의 Audio 파일 선택이 완료된다. <br> Source가 생성된다. |
| Constraints | Audio Source로서 WAV 파일만 지원한다. |
| 평가 방법 | 선택한 Audio 파일만큼 source가 생성됬는지 확인한다. |


***

####  **Listner 와 Source 위치 선택** 
| 항목 | Listner 와 Source 위치 선택 |
| --- | ----------------------------|
| Pre Condition | 1. Source 선택 완료 |
| Main Scenario | 1. App 은 새롭게 선택된 Source들을 Listner를 중심으로 임의 배치해 제시한다. <br> 2. 사용자는 Drag & Drop를 통하여 Source와 Listener 위치를 자유롭게 조정한다. <br> 3. 사용자는 Play 버튼을 눌러 위치가 반영된 Sound를 재생한다. |
| Alternative<br>Scenario | A.1	이미 위치 선정된 source와 listener 정보는 last memory 되어 새작업 수행 전까지 유진된다. <br> A.3 자동 재생 Option을 두어 Drop과 동시에 Position이 반영된 Sound를 재생할 수 있도록 한다. |
| Exception<br>Scenario | E.3. 재생이 불가능한 파일의 경우 사용자에게 재생 불가 메시지를 보여주고 선택 Source에서 자동 삭제한다.|
| Post Condition | Source와 Listener 위치가 정해지고 3D sound가 재생된다. |
| Constraints | 3D Sound가 지원되는 HW 사용 |
| 평가 방법 | Source와 Listener 위치에 따라 소리가 재생됨을 확인한다. |

## <a name="mediacontent"></a> 타이젠 미디어 컨텐츠 API란?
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
### Pre-requisites
```tizen-manifest.xml```에 권한을 추가해야한다.  

```xml
<privileges>
   <!--To insert content-->
   <privilege>http://tizen.org/privilege/content.write</privilege>
   <!--To access a storage to insert content-->
   <privilege>http://tizen.org/privilege/mediastorage</privilege>
</privileges>
``` 

### 소스 코드

>```<mediacontentcontroller.h>```와 ```<mediacontentcontroller.cpp>```를 다룬다.  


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
| media_filter_create() | filter를 생성한다 |
| createcondition() | param에 해당되는 조건 String을 생성한다 | 
| media_filter_set_condition() | 필터에 조건을 설정한다 |
| media_filter_set_order() | 필터에 정렬 순서를 설정한다 |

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


## <a name="head4"></a>OpenAL이란?
####1. 3D 사운드를 위한 GPL 기반 cross-platform 사운드 라이브러리
####2. 세 가지 기본 객체를 사용
  1. Buffers, Sources, and a Listener
    * Buffer
      * PCM sampled data(wav 파일 내용) 그 자체
    * Source
      * 3차원 공간에서 위치를 가질 수 있는 음원에 해당
      * 재생 단위
      * Buffer와 연결되는 대상
    * Listener
      * 오직 하나의 listener만이 생성 가능함
      * Source가 3차원 공간에서 Listener에게 어떻게 들릴 지는 Listener가 Source의 어느 방향/어느 위치에 있느냐에 따라 달라짐

####3. OpenAL 특징
  1. 최소 한 개 이상의 Device가 필요
  2. 한 Device는 최소 한 개 이상의 Context를 가져야함
  3. 한 Context는 최소한 한 개 이상의 Source와 한 개의 Listener를 가져야함
  4. 한 소스에는 최소 한 개 이상의 버퍼가 연결되어야함
  5. Buffer는 Context에 속하지 않으며, 모든 Context들에 의해 공유됨

![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/openal.PNG)

OpenAL에 대한 자세한 내용은 아래 참고

[OpenAL Programmer's Guide](https://www.openal.org/documentation/OpenAL_Programmers_Guide.pdf)

[OpenAL 1.1 Specification and Reference](https://www.openal.org/documentation/openal-1.1-specification.pdf)


## <a name="head5"></a>3D Audio Manager Model 구현

###Model의 역할
1. Media Content의 함수를 호출하여 기기내의 오디오 파일의 path를 가져온다.
1. 오디오 파일의 path를 View로 전달한다.
1. Buffer를 생성하고, Source를 생성해서 서로 연결한다.
1. Context 영역을 관리한다.

###소스코드
> ``<audiomanagermodel.*>``, ``<buffer.*>``, ``<source.*>``, ``<context.*>``를 다룬다.

####OpenAL 초기화
Context 클래스에서 device와 context를 생성하여 OpenAL을 초기화한다.
```c++
Context::Context()
{
	const ALCchar * m_defaultDeviceName = alcGetString(NULL, ALC_DEFAULT_DEVICE_SPECIFIER);
	m_device = alcOpenDevice(m_defaultDeviceName);
	m_contextID = alcCreateContext(m_device, NULL);
	alcMakeContextCurrent(m_contextID);
}
```
| Function | Description |
|------|-------------|
| alcOpenDevice() | OpenAL API, open default device | 
| alcCreateContext() | OpenAL API, create context |
| alcMakeContextCurrent() | OpenAL API, set active context |

####Source Update
```c++
void AudioManagerModel::UpdateSource(const std::vector<unsigned int>& selectedsourceindex)
{
	removeAllSources();
	createSources(selectedsourceindex);
	m_context.ResetSource();
}
```
| Function | Description |
|------|-------------|
| removeAllSources() | 이전에 생성된 Source를 제거한다. | 
| createSources() | Source를 생성한다. |
| Context::ResetSource() | Context를 reset한다. |

:information_source: 코드 설명  
`selectedsourceindex : 사용자가 선택한 오디오 인덱스`  
source의 개수를 갱신 할 때 UpdateSource함수를 호출한다.  
source의 개수를 갱신 할 때 이전에 생성한 source를 모두 지우고,  
사용자가 선택한 오디오 인덱스 개수만큼 source를 생성한다.  

####Buffer, Source Create
```c++
bool Buffer::GenerateBuffer(std::string waveFilePath)
{
	SUB_FORMAT_INFO formatInfo = {0, 0};
	if(!parseWave(&formatInfo, waveFilePath))
	{
		std::string msg = "audio file is not good.";
		dlog_print(DLOG_FATAL, "Buffer", msg.c_str());
		return false;
	}
	ALuint buffer;
	alGenBuffers(1, &buffer);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_FATAL, "ALContext", "alGenBuffers error:%d", ret);
		return false;
	}
	m_buffer = buffer;
	alBufferData(m_buffer, formatInfo.format, m_waveBuf, m_waveFileSize, formatInfo.sampleRate);
	return true;
}
```
| Function | Description |
|------|-------------|
| parseWave() | 순차적으로 오디오 파일을 읽어, 오디오 data만 추출한다. | 
| alGenBuffers() | OpenAL API, OpenAL buffer ID를 요청한다. |
| alBufferData() | OpenAL API, OpenAL buffer와 추출한 오디오 data를 연결한다. |

:information_source: 코드 설명  
Buffer::parseWave(SUB_FORMAT_INFO* formatInfo, std::string waveFilePath)을 보면,  
fopen()  
readRiffHeader()  
readWaveFormat()  
readWaveDataInfo()  
readWaveData()  
fclose()  
순으로 함수가 호출되는데, 먼저 파일을 열고 오디오 wave file구조에 따라 순차적으로 파일을 읽어 최종적으로 wave data만 추출한다.
```c++
void Source::GenerateSource(ALuint buffer)
{
	ALuint source;
	alGenSources(1, &source);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_FATAL, "ALContext", "alGenSources error:%d", ret);
	}

	alGetSourcef(source, AL_MAX_GAIN, &m_max_gain);
	alGetSourcef(source, AL_MIN_GAIN, &m_min_gain);
	alGetSourcef(source, AL_MAX_DISTANCE, &m_max_distance);
	alGetSourcef(source, AL_REFERENCE_DISTANCE, &m_reference_distance);
	dlog_print(DLOG_DEBUG, "ALContext", "MAX_GAIN:%f, MIN_GAIN:%f, MAX_DIST:%f, REF_DIST:%f ", m_max_gain, m_min_gain, m_max_distance, m_reference_distance);
	alSourcef(source, AL_GAIN, m_max_gain);
	alSourcef(source, AL_MAX_DISTANCE, 5.0f);
	alSource3f(source, AL_POSITION, 0.0f, 0.0f, 0.0f);
	alSourcei(source,AL_LOOPING,AL_TRUE);
	alSourcei(source, AL_BUFFER, buffer);
	m_source = source;
}
```
| Function | Description |
|------|-------------|
| alGenSources() | OpenAL API, OpenAL source ID를 요청한다. | 
| alSource*() | OpenAL API, OpenAL source 속성을 설정한다. |

> | OpenAL Parameter | Description |
> |------|-------------|
> | AL_GAIN | source의 소리를 설정 | 
> | AL_MAX_DISTANCE | source와 listener의 최대거리를 설정 |
> | AL_POSITION | source의 위치를 설정 |
> | AL_LOOPING | source의 반복재생 여부 |
> | AL_BUFFER | source와 buffer를 연결 |
:exclamation: AL_MAX_DISTANCE parameter를 이용하여, source와 listener의 최대거리를 설정한다. 설정된 거리를 기준으로 source와 listener의 거리를 정규화하여 3D sound 효과를 낼수있다.

OpenAL alSource*() 함수에 에대한 자세한 내용은 [openal-1.1-specification](https://www.openal.org/documentation/openal-1.1-specification.pdf) p31 참고

####Context push, pop
생성된 Source를 Context에 포함시켜 3D 사운드 효과를 낸다.
```c++
void Context::Push(Source* source)
{
	m_ImportSourceIdx.push_back(source);
}

void Context::Pop(Source* source)
{
	for(int i = 0 ; i < m_ImportSourceIdx.size() ; i++)
	{
		if(m_ImportSourceIdx[i] == source)
		{
			m_ImportSourceIdx.erase(m_ImportSourceIdx.begin() + i);
			break;
		}
	}
}
```

####Sources Play, Stop
```c++
void Context::Play()
{
	ALuint source[MAXNUM];
	convertVecToArr(source);
	alSourcePlayv(m_ImportSourceIdx.size(), source);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_FATAL, "ALContext", "alSourcePlayv error:%d", ret);
	}
}
```
| Function | Description |
|------|-------------|
| alSourcePlayv() | OpenAL API, OpenAL context에 포함된 모든 source들을 재생한다. |
```c++
void Context::Stop()
{
	ALuint source[MAXNUM];
	convertVecToArr(source);
	alSourceStopv(m_ImportSourceIdx.size(), source);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_FATAL, "ALContext", "alSourceStopv error:%d", ret);
	}
}
```
| Function | Description |
|------|-------------|
| alSourceStopv() | OpenAL API, OpenAL context에 포함된 모든 source들의 재생을 중지한다. | 

:exclamation: Context::Play(), Context::Stop()에서 context에 포함된 모든 source들을 play하거나 stop하기 전에 Context::convertVecToArr(ALuint* arr) 함수를 호출한다. 이는 OpenAL API parameter형식을 맞춰주기 위해서 이다.

## <a name="EFL"></a>3D Audio Manager EFL

***

### EFL (Enlightenment Foundation Libraries)
타이젠 네이티브 API는 EFL을 메인으로 구성되어 있으며, EFL은 여러 가지 라이브러리가 합쳐진 모음이다.  

자세한 설명은 참조 문헌을 살펴본다.  
* [Tizen Native Applicaiton 개발 가이드](https://developer.tizen.org/sites/default/files/documentation/guide_to_developing_tizen_native_application_ko_1.pdf)  
* [EFL API References](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__EFL__Group.html)  

![](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.tutorials/html/images/efl_libraries.png)

상위 라이브러리는 하위 라이브러리를 참조한다. 예를 들어서, Elementary는 하위의 모든 라이브러리들에 의존하고 있으며
Ecore같은 경우 Evas, Eet, Eina를 참조한다

* Eina : EFL의 가장 기본이 되는 자료구조 라이브러리
* Edje : 복잡한 GUI 구성을 위한 기능 제공, 
* Ecore : 사용자 편의를 위해 제공되는 시스템 기반 라이브러리(메인루프, 타이밍, 이벤트, 커넥션, IPC, 쓰레드 등)
* Evas : 캔버스의 역할 담당, 윈도우 내에 이미지, 사각형, 선, 텍스트 등을 표현, 모든 출력물은 객체화
* Elementary : 위젯 툴킷 라이브러리, 버튼, 리스트, 레이블 등 제공

***  

### 소스 코드  

#### 관련 헤더파일  

| Header | Description |
| ------ | ----------- |
| audioroom | Listener와 Source 객체가 생성되고 위치와 이벤트에 관한 기능 제공 |
| buttonpack | Source 객체의 버튼 생성 및 정보 제공 |
| listenerinroom | Listener 객체를 audioroom 에 생성하는 기능 제공 |
| mainview | 어플리케이션 초기에 보여질 화면 설계, 객체들의 위치와 이벤트에 관한 기능 제공 |
| objectinroom | 객체들의 위치와 표현에 관련된 기능 제공 |
| sourceinroom | source 객체들의 생성 및 정보 제공 | 
| srcselectionview | 미디어 컨텐츠로부터 source 객체를 선택하는 환경 제공 |
| view | 어플리케이션의 기본적인 UI에 관한 기능 제공 |

#### AudioRoom  
> Listener와 Source 객체가 나타날 Room 객체이다.

```c++
void AudioRoom::Create(Evas_Object* box)
{
	m_eventrect = evas_object_rectangle_add(evas_object_evas_get(box));
	if(m_eventrect == NULL)
	{
		throw std::runtime_error("fail to create an audio room");
	}
	evas_object_size_hint_weight_set(m_eventrect, EVAS_HINT_EXPAND, EVAS_HINT_EXPAND);
	evas_object_size_hint_align_set(m_eventrect, EVAS_HINT_FILL, EVAS_HINT_FILL);
	evas_object_color_set(m_eventrect, 255, 255, 255, 255);
	evas_object_repeat_events_set(m_eventrect, EINA_TRUE);
	elm_box_pack_end(box, m_eventrect);
	evas_object_show(m_eventrect);

	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_DOWN, mousedown_cb, this);
	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_MOVE, mousemove_cb, this);
	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_UP, mouseup_cb, this);

	//TODO: remove all constants
	for(int i = 0; i < ROOM_SOURCE_MAX; ++i)
	{
		SourceinRoom* source = new SourceinRoom();
		source->Create(150 + 500*(i%2), 350+(i*100),(RoomSourceType)i, m_eventrect);
		m_objects[i] = (ObjectinRoom*)source;
	}
	ListenerinRoom* listener = new ListenerinRoom();
	listener->Create(300, 450, m_eventrect);
	m_objects[LISTENER_INDEX] = (ObjectinRoom*)listener;
}
```
| Function | Description |
| -------- | ----------- |
| evas_object_rectangle_add() | Evas 객체 box에 rectangle 객체를 생성한다 |
| evas_object_size_hint_weight_set() | Evas 객체의 크기 가중치를 설정한다 |
| evas_object_size_hint_aligh_set() | Evas 객체의 정렬을 설정한다 |
| evas_object_color_set() | Evas 객체의 색상을 설정한다 |
| evas_object_repeat_events_set() | Evas 오브젝트의 반복 상태를 설정한다 |
| elm_box_pack_end() | m_eventrect 객체를 box 객체에 추가한다 |
| evas_object_show() | Evas 객체를 화면에 띄운다 |
| evas_object_event_callback_add() | Evas 객체에서 발생하는 이벤트 콜백 함수를 등록한다 |
| Create() | 선택된 소스 객체들을 생성한다 |




***

#### 3D Audio Manager 어플리케이션 기본 화면
![](https://cloud.githubusercontent.com/assets/11785361/16574871/6ede12e4-42be-11e6-8108-606364e2fc1d.PNG)

>Room 객체 위에 Listener 객체가 있다.  
화면 하단에 재생, 정지, 추가, 종료 버튼이 있다.


* ```BTPackParam``` : 선택된 객체에 대한 파일 명, 아이콘 주소, 콜백 함수를 갖고 있는 구조체이다.

```c++
typedef struct _BTPackParam
{
	_BTPackParam(const char* _text, const char* _image_path, Evas_Smart_Cb _cbfunc, void* _data)
	{
		if(_text)
			text = _text;
		if(_image_path)
			image_path = _image_path;
		cbfunc = _cbfunc;
		data = _data;
	}
	_BTPackParam()
	:cbfunc(NULL), data(NULL)
	{

	}
	std::string text;
	std::string image_path;
	Evas_Smart_Cb cbfunc;
	void* data;
}BTPackParam;
```

```c++
void MainView::add_defaultbtns()
{
	std::vector<BTPackParam> functionbtn_params;
	functionbtn_params.push_back(BTPackParam(NULL, "images/play.png", MainView::clicked_play_cb, (void*)this));
	functionbtn_params.push_back(BTPackParam(NULL, "images/stop.png", MainView::clicked_stop_cb, (void*)this));
	functionbtn_params.push_back(BTPackParam(NULL, "images/plus.png", MainView::clicked_srcsel_cb, (void*)this));
	functionbtn_params.push_back(BTPackParam(NULL, "images/exit.png", MainView::clicked_exit_cb, (void*)this));
	m_pack->AddPacksHorizontally(functionbtn_params);
}
```
버튼들은 순서대로 다음과 같은 콜백 함수를 호출한다.  
* ```clicked_play_cb``` : 소스를 재생
* ```clcicked_stop_cb``` : 재생 정지
* ```clcicked_srcsel_cb``` : 소스 선택
* ```clcicked_exit_cb``` : 어플리케이션 종료

***

#### 소스 선택 화면

> 소스는 최대 5개까지 선택 가능하다. 

![](https://cloud.githubusercontent.com/assets/11785361/16577518/bacc17fc-42d0-11e6-8677-c86d90ae33dc.png)  

```c++
Evas_Object* SrcSelectionView::get_genlist_content(int idx, Evas_Object *obj, void *data)
{
	Evas_Object* checkbox = elm_check_add(obj);
	elm_object_style_set(checkbox, "on&off"); //"default");

	Eina_Bool checked = (isalreadyselected(idx))?EINA_TRUE:EINA_FALSE;
	elm_check_state_set(checkbox, checked);

	evas_object_smart_callback_add(checkbox, "changed", src_selected_cb, data);

	evas_object_size_hint_align_set(checkbox, 0.7, EVAS_HINT_FILL);
	evas_object_size_hint_weight_set(checkbox, 1, 1);

	return checkbox;
}
```
| Function | Description |
| -------- | ----------- |
| elm_check_add() | Check 객체를 추가한다 |
| elm_object_style_set() | Widget의 스타일을 설정한다 |
| elm_check_state_set() | Check 객체의 on/off 상태를 설정한다 | 
| evas_object_smart_callback_add() | 이벤트에 대한 콜백 함수```src_selected_cb```를 등록한다 |


***

#### 소스 선택 후  

> 소스를 선택하면 버튼이 추가된다.  
추가된 버튼을 눌러주면 Room 안에 들어가게 된다. :arrow_right:  ```void ObjectinRoom::Show()```  
다시 버튼을 눌러주면 Room 안에서 나오게 된다. :arrow_right: ```void ObjectinRoom::Hide()```  

![](https://cloud.githubusercontent.com/assets/11785361/16577516/ba883992-42d0-11e6-8d81-916f1e91ec2d.png)  
 
```c++
void MainView::add_sourcebtns(const std::vector<RoomSourceProperty>& sources)
{
	std::vector<BTPackParam> sourcebtn_params;
	for(unsigned int i = 0; i < sources.size(); ++i)
	{
		m_srcbtnindexmap[i].index = sources[i].sourceidx;
		const char* name = sources[i].name.c_str();
		const char* icon_path = m_room->GetSourceIconPath(sources[i].sourceidx);
		Evas_Smart_Cb cbfunc = m_srcbtnindexmap[i].cbfunc;
		sourcebtn_params.push_back(BTPackParam(name, icon_path, cbfunc, (void*)this));
	}
	m_pack->AddPacksHorizontally(sourcebtn_params);
}
```
  
* ```sourcebtn_params``` : 소스 버튼에 대한 정보를 담고 있는 벡터 구조체이다
* ```AddPacksHorizontally()``` : 선택한 소스들을 보여준다

```c++
void ObjectinRoom::create(Evas_Coord x, Evas_Coord y, Evas_Object* parent)
{
	m_size = (int) 40 * elm_config_scale_get();
	m_object = elm_image_add(evas_object_evas_get(parent));
	std::string resource_path = app_get_resource_path();
	resource_path += geticonpath();
	elm_image_file_set(m_object, resource_path.c_str(), NULL);
	if (evas_object_image_load_error_get(m_object) != EVAS_LOAD_ERROR_NONE)
	   return;
	evas_object_resize(m_object, m_size, m_size);
	evas_object_move(m_object, x - (m_size/2), y - (m_size/2));
	evas_object_pass_events_set(m_object, EINA_TRUE);

	m_parent = parent;
}
```
| Function | Description |
| -------- | ----------- |
| elm_config_scale_get() | 기본 스케일 값 가져오기 |
| elm_image_add() | 새로운 이미지를 주어진 parent에 추가한다 |
| evas_object_evas_get() | 주어진 객체가 있는 Evas canvas를 가져온다 |
| app_get_resource_path() | resource directory의 절대 경로를 가져온다 |
***

#### Listener & Source 객체 이동  

> Listener와 Source 객체를 Room 안 에서 자유자재로 움직여 OpenAL 적용을 확인해 볼 수 있다.  

![](https://cloud.githubusercontent.com/assets/11785361/16577517/bab688d8-42d0-11e6-91c5-369a8acdf442.png)  

```c++
void MainView::locateobjects()
{
	EvasCoordRect rect = m_room->GetRect();
	Pos pos = m_room->GetListenerPos();
	Posf posf = convertrelativepos(rect, pos);
	getModel()->LocateListener(posf.x, posf.y, posf.z);

	getModel()->ResetSource();
	std::vector<ObjectPos> sources_pos;
	m_room->GetPosofSourcesinRoom(sources_pos);
	for(int i = 0; i < sources_pos.size(); ++i)
	{
		posf = convertrelativepos(rect, sources_pos[i].pos);
		getModel()->LocateSource(sources_pos[i].objidx, posf.x , posf.y, posf.z);
		getModel()->PushSource(sources_pos[i].objidx);
	}
}
```

| Function | Description |
| -------- | ----------- |
| GetListenerPos() | Listener 객체의 위치를 가져온다 |
| GetPosofSourceinRoom | 소스들의 위치를 가져온다 |
| convertrelativepos() | 상대적 위치로 변경한다 |
| LocateListener() | Listener 객체의 위치를 설정한다 |
| LocateSource() | 소스의 위치를 설정한다 |
| ResetSource() | Room을 초기화한다 |
| PushSource() | 소스를 Room 객체에 추가한다 |
***

## <a name="head7"></a>빌드 및 실행
> [tizen-multimedia-apps/audiomanager/](https://github.com/hereforu/tizen-multimedia-apps/tree/master/audiomanager)

1. tizen-multimedia-apps/audiomanager/ 폴더 다운로드
1. tizen project를 생성
1. 다운받은 폴더를 import
1. APP 실행