# <img src="https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png" width="50%">

##Multimedia Native App 만들기 - 1. 3D Audio Manager**

1. [Application 개요](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#brief)
1. [화면 구성](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#views)
1. [OpenAL](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#openal)
1. [Model 구현](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#model)
1. [3D Audio Manager UI(EFL)](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#efl)

## <a name="brief"></a> PhotoBrowser Application 개요

3D Audio Manager Application은 단말에 저장되어 있는 WAV 파일들(최대 5개)을 공간에 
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


## <a name="openal"></a>OpenAL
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

<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/openal.png" width="60%">


OpenAL에 대한 자세한 내용은 아래 참고

[OpenAL Programmer's Guide](https://www.openal.org/documentation/OpenAL_Programmers_Guide.pdf)

[OpenAL 1.1 Specification and Reference](https://www.openal.org/documentation/openal-1.1-specification.pdf)


## <a name="model"></a>3D Audio Manager Model 구현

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
void Context::Create()
{
	const ALCchar* defaultDeviceName = alcGetString(NULL, ALC_DEFAULT_DEVICE_SPECIFIER);
	if(defaultDeviceName == NULL)
	{
		throw std::runtime_error("fail to alcGetString");
	}
	m_device = alcOpenDevice(defaultDeviceName);
	if(m_device == NULL)
	{
		throw std::runtime_error("fail to alcOpenDevice");
	}
	ALCint attribs[] = {ALC_HRTF_SOFT, ALC_TRUE, 0 };
	m_context = alcCreateContext(m_device, attribs);
	if(m_context == NULL)
	{
		Destroy();
		throw std::runtime_error("fail to alcCreateContext");
	}
	if(alcMakeContextCurrent(m_context) == ALC_FALSE)
	{
		Destroy();
		throw std::runtime_error("fail to alcMakeContextCurrent");
	}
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
	ALuint source[MAXNUM]={0, };
	convertVecToArr(source);
	alSourcePlayv(m_ImportSourceIdx.size(), source);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_ERROR, "ALContext", "alSourcePlayv error:%d", ret);
	}
}
```
| Function | Description |
|------|-------------|
| alSourcePlayv() | OpenAL API, OpenAL context에 포함된 모든 source들을 재생한다. |
```c++
void Context::Stop()
void Context::Stop()
{
	ALuint source[MAXNUM]={0, };
	convertVecToArr(source);
	alSourceStopv(m_ImportSourceIdx.size(), source);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_ERROR, "ALContext", "alSourceStopv error:%d", ret);
	}
}

```
| Function | Description |
|------|-------------|
| alSourceStopv() | OpenAL API, OpenAL context에 포함된 모든 source들의 재생을 중지한다. | 

:exclamation: Context::Play(), Context::Stop()에서 context에 포함된 모든 source들을 play하거나 stop하기 전에 Context::convertVecToArr(ALuint* arr) 함수를 호출한다. 이는 OpenAL API parameter형식을 맞춰주기 위해서 이다.

## <a name="efl"></a>3D Audio Manager EFL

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
		throw std::runtime_error("fail to evas_object_rectangle_add in audio room");
	}
	evas_object_size_hint_weight_set(m_eventrect, EVAS_HINT_EXPAND, EVAS_HINT_EXPAND);
	evas_object_size_hint_align_set(m_eventrect, EVAS_HINT_FILL, EVAS_HINT_FILL);
	evas_object_color_set(m_eventrect, 255, 255, 255, 255);
	evas_object_repeat_events_set(m_eventrect, EINA_TRUE);
	elm_box_pack_end(box, m_eventrect);

	m_gesturelayer = elm_gesture_layer_add(box);
	if(m_gesturelayer == NULL)
	{
		throw std::runtime_error("fail to elm_gesture_layer_add in audio room");
	}
	elm_gesture_layer_attach(m_gesturelayer, m_eventrect);
	evas_object_show(m_eventrect);

	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_DOWN, mousedown_cb, this);
	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_MOVE, mousemove_cb, this);
	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_UP, mouseup_cb, this);

	elm_gesture_layer_cb_set(m_gesturelayer, ELM_GESTURE_N_DOUBLE_TAPS, ELM_GESTURE_STATE_END,
			dbclick_cb, this);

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
| elm_gesture_layer_add() | 새로운 gesture layer 객체를 생성한다 |
| elm_gesture_layer_attach() | gesture layer에 Evas 객체를 추가한다 |
| evas_object_show() | Evas 객체를 화면에 띄운다 |
| evas_object_event_callback_add() | Evas 객체에서 발생하는 이벤트 콜백 함수를 등록한다 |
| elm_gesture_layer_cb_set() | gesture 의 상태 변화 알림을 받는 콜백 함수를 등록한다 |
| Create() | 선택된 소스 객체들을 생성한다 |
  
> 참조 : [Tizen Native API : Gesture layer](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__Elm__Gesture__Layer.html)




***

#### 3D Audio Manager 어플리케이션 기본 화면
![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/main_page.png)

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

![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/genlist_page.png)  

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

![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/selected_source_page.png)  
 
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

![](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/position_page.png)  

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
