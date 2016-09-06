# <img src="https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png" width="50%">

##Multimedia Native App 만들기 - 1. 3D Audio Manager**

1. [Application 개요](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#brief)
1. [화면 구성](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#views)
1. [OpenAL](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#openal)
1. [OpenAL 활용](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#model)
1. [3D Audio Manager UI(EFL)](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager#efl)

## <a name="brief"></a> PhotoBrowser Application 개요

3D Audio Manager Application은 Listener와 단말에 저장되어 있는 WAV 파일들(최대 5개)을 공간에 배치하고, 그 위치를 반영하여 Sound를 재생할 수 있는 application이다.

개발자는 3D Audio Manager Application을 통해 Tizen Native 개발 환경에서 OpenAL의 활용 예를 확인할 수 있다.

## <a name="views"></a> 화면 구성

* MainView: Listener와 Sources 공간 배치 및 재생

> [mainview.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/mainview.h)
> [mainview.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/mainview.cpp)

* SrcSelectionView: Source로 사용할 Wave 파일 선택

> [srcselectionview.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/srcselectionview.h)
> [srcselectionview.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/srcselectionview.cpp)


MainView 하단 + 버튼을 누르면 단말에 들어 있는 Wav 파일들을 source로 선택할 수 있다. 선택 후, 다시 MainView로 돌아오면 각 Source 들에 대한 button이 생성된다. 사용자는 이 버튼을 사용하여 source를 room에 배치하거나 뺄 수 있다. icon drag를 통해서 soruce와 listener의 위치를 바꾸어가며 재생할 수 있다.

![photo_views](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/audio_views.png)


## <a name="openal"></a>OpenAL
####1. OpenAL은 다양한 audio application에서 사용할 수 있는 3D 사운드를 위한 cross-platform 사운드 라이브러리이다.
####2. 세 가지 기본 객체를 사용
  1. Buffers, Sources, and a Listener
    * Buffer
      * PCM data를 담고 있는 객체
    * Source
      * 3차원 공간에서 위치를 가질 수 있는 음원에 해당
      * 재생 단위
      * Buffer와 연결되는 대상
    * Listener
      * 오직 하나의 listener만이 생성 가능함
      * Source가 3차원 공간에서 Listener에게 어떻게 들릴 지는 Listener가 Source의 어느 방향/어느 위치에 있느냐에 따라 달라진다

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


## <a name="model"></a>3D OpenAL 활용

* Buffer 구현

> Buffer class는 WAV 파일을 열어 PCM data를 읽어 들여 Buffer 객체를 생성하는 기능을 수행한다.

> [buffer.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/buffer.h)
> [buffer.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/buffer.cpp)

> ```{.c++}
#include <AL/al.h>
#include <AL/alc.h>
class Buffer
{
public:
	Buffer();
	~Buffer();
	bool GenerateBuffer(const char* wavefilepath);
	void Destroy();
	int GetDataSize();
	int GetFormat(short numChannels, short bitsPerSample);
	ALuint GetBufferID();
private:
	...
};
```

>* `GenerateBuffer` 함수는 WAV 파일을 입력으로 받아 parsing을 하고 위치 기반 재생이 가능한 Mono 타입이면 Buffer를 생성한다. 설명을 간단히 하기 위해서 sample code에서 예외 처리 하는 부분은 삭제하였다. OpenAL 함수는 `alGetError`를 통해서 error 체크가 가능하며, 이에 대한 적절한 예외 처리가 필요하다.

> ```{.c++}
bool Buffer::GenerateBuffer(const char* wavefilepath)
{
	SUB_FORMAT_INFO formatInfo = {0, 0};
	if(!parseWave(&formatInfo, wavefilepath))
	{
		return false;
	}
	alGenBuffers(1, &m_buffer);
	alBufferData(m_buffer, formatInfo.format, m_waveBuf, m_waveFileSize, formatInfo.sampleRate);
	return true;
}
```

>>* `parseWave` 는 입력된 WAV 파일을 열어 필요한 정보와 data를 추출한다.

>> ```{.c++}
bool Buffer::parseWave(SUB_FORMAT_INFO* formatInfo, const char* wavefilepath)
{
	FILE* fp = NULL;
	if ((fp = fopen(wavefilepath, "rb")) == NULL)
		return false;
	if(readRiffHeader(fp) == false)
	{
		fclose(fp);
		return false;
	}
	if((m_waveFileSize = readwavedatainfo_and_get_wavefilesize(readwaveformat_and_get_chunksize(formatInfo, fp), fp))==0)
	{
		fclose(fp);
		return false;
	}
	if(readPCM(fp, m_waveFileSize, &m_waveBuf)==false)
	{
		fclose(fp);
		return false;
	}
	fclose(fp);
	return true;
}
```

>>>* `readRiffHeader`는 파일의 첫 부분이 "RIFFWAVE" tag로 시작하는지 확인하는 함수이다.

>>> ```{.c++}
bool Buffer::readRiffHeader(FILE* waveFile)
{
	struct RIFF_Header riffHeader;
	if(fread(&riffHeader, sizeof(struct RIFF_Header), 1, waveFile)==1)
	{
		if ((riffHeader.chunkID[0] == 'R' &&
			riffHeader.chunkID[1] == 'I' &&
			riffHeader.chunkID[2] == 'F' &&
			riffHeader.chunkID[3] == 'F') &&
			(riffHeader.format[0] == 'W' &&
			riffHeader.format[1] == 'A' &&
			riffHeader.format[2] == 'V' &&
			riffHeader.format[3] == 'E'))
		{
			return true;
		}
	}
	dlog_print(DLOG_ERROR, "Buffer", "fail to readRiffHeader");
	return false;
}
```

>>>* `readwaveformat_and_get_chunksize`는 파일의 foramt을 확인하는 함수로서 "fmt" tag를 확인하고 sample rate와 bits per sample 정보를 확인한다.

>>> ```{.c++}
int Buffer::readwaveformat_and_get_chunksize(SUB_FORMAT_INFO* formatInfo, FILE* waveFile)
{
	struct WAVE_Format waveFormat;
	if(fread(&waveFormat, sizeof(struct WAVE_Format), 1, waveFile)==1)
	{
		if (waveFormat.subChunkID[0] == 'f' &&
			waveFormat.subChunkID[1] == 'm' &&
			waveFormat.subChunkID[2] == 't' &&
			waveFormat.subChunkID[3] == ' ')
		{
			formatInfo->sampleRate = waveFormat.sampleRate;
			formatInfo->format = getFormat(waveFormat.numChannels, waveFormat.bitsPerSample);
			return waveFormat.subChunkSize;
		}
	}
	dlog_print(DLOG_ERROR, "Buffer", "fail to readWaveFormat");
	return 0;
}
```

>>>* `readwavedatainfo_and_get_wavefilesize`는 파일의 pcm data 영역을 확인하는 함수로서 "data" tag를 확인하고 PCM Data chunk size를 얻는다.

>>> ```{.c++}
int Buffer::readwavedatainfo_and_get_wavefilesize(int subChunkSize, FILE* waveFile)
{
	struct WAVE_Data waveData;
	if (subChunkSize > 16)
	{
		fseek(waveFile, sizeof(short), SEEK_CUR);
	}
	if(fread(&waveData, sizeof(struct WAVE_Data), 1, waveFile)==1)
	{
		if (waveData.subChunkID[0] == 'd' &&
			waveData.subChunkID[1] == 'a' &&
			waveData.subChunkID[2] == 't' &&
			waveData.subChunkID[3] == 'a')
		{
			return waveData.subChunk2Size;
		}
	}
	dlog_print(DLOG_ERROR, "Buffer", "fail to readWaveDataInfo");
	return 0;
}
```

>>* `readPCM`을 통해 data chunk size 크기의 PCM data를 읽어 `m_waveBuf`에 저장한다 .

>>* `alGenBuffers`로 Buffer 객체를 생성하고 `alBufferData`로 `m_waveBuf`에 저장된 PCM을 Buffer 객체에 연결한다.


* Source 구현

> Source class는 Buffer와 연결된 Source 객체를 생성한다.

> [source.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/source.h)
> [source.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/source.cpp)

> ```{.c++}
#include <AL/al.h>
#include <AL/alc.h>
class Source
{
public:
	Source();
	~Source();
	void GenerateSource(ALuint buffer);
  void SetSourcePos(float x, float y, float z);
	void Destroy();
	void Play();
	ALuint GetSourceId();
private:
	...
};
```

>>* `GenerateSource`는 `alGenSources`를 통해 Source를 생성하여 Buffer와 연결하고 Application에서 필요한 몇 가지 property를 설정한다. `AL_MAX_DISTANCE` 는 room 안에서 거리 정규화를 위해서 설정하였고 `AL_LOOPING`은 효과를 느낄 수 있도록 반복 재생하기 위해서 설정하였다.

>>```{.c++}
void Source::GenerateSource(ALuint buffer)
{
	ALuint source;
	alGenSources(1, &source);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_FATAL, "ALContext", "alGenSources error:%d", ret);
	}
	alSourcef(source, AL_GAIN, 1.0f);
	alSourcef(source, AL_MAX_DISTANCE, 5.0f);
	alSource3f(source, AL_POSITION, 0.0f, 0.0f, 0.0f);
	alSourcei(source, AL_LOOPING, AL_TRUE);
	alSourcei(source, AL_BUFFER, buffer);
	m_source = source;
}
```

>>* `SetSourcePos`는 source의 3D position을 설정하는 함수이다. OpenAL의 `alSource3f`의 `AL_POSITION`를 사용하여 설정한다.

>>```{.c++}
void Source::SetSourcePos(float x, float y, float z)
{
	alSource3f(m_source, AL_POSITION, x, y, z);
	dlog_print(DLOG_DEBUG, "Source", "source:%u, (%f, %f, %f)", m_source, x, y, z);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_ERROR, "Source", "alSource3f error:%d", ret);
	}
}
```

* Context 구현

> Context class는 Listener와 Source를 배치하고 실제 위치가 반영되어 합성된 소리를 재생한다.

> [context.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/context.h)
> [context.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/context.cpp)

> ```{.c++}
#include <AL/al.h>
#include <AL/alc.h>
class Context
{
public:
	Context();
	~Context();
	void Create();
	void Destroy();
  void Push(Source* source);
	void Pop(Source* source);
	void ResetSource();
	void SetListenerPos(float x, float y, float z);
	void Play();
	void Stop();
private:
	...
};
```


>* `Create` 함수에서 device와 context를 생성하여 OpenAL을 초기화한다.

>```c++
void Context::Create()
{
	const ALCchar* defaultDeviceName = alcGetString(NULL, ALC_DEFAULT_DEVICE_SPECIFIER);
	m_device = alcOpenDevice(defaultDeviceName);
	ALCint attribs[] = {ALC_HRTF_SOFT, ALC_TRUE, 0 };
	m_context = alcCreateContext(m_device, attribs);
	if(alcMakeContextCurrent(m_context) == ALC_FALSE)
	{
		Destroy();
		throw std::runtime_error("fail to alcMakeContextCurrent");
	}
}
```
>| Function | Description |
|------|-------------|
| alcOpenDevice() | Default Device를 open한다 |
| alcCreateContext() | Default Device에서 운용될 Context를 생성한다 |
| alcMakeContextCurrent() | 생성된 Context를 활성화한다 |


>* `Push` 와 `Pop` 함수를 통해서 현재 Context에 포함될 Source List를 관리한다.

>```c++
void Context::Push(Source* source)
{
	m_ImportSourceIdx.push_back(source);
}
void Context::Pop(Source* source)
{
	for(int i = 0 ; i < m_ImportSourceIdx.size() ; i++)
	{  //remove the given source if it is in the m_ImportSourceIdx vector
		if(m_ImportSourceIdx[i] == source)
		{
			m_ImportSourceIdx.erase(m_ImportSourceIdx.begin() + i);
			break;
		}
	}
}
```

>* `SetListenerPos`는 listener의 3D 위치를 설정하는 함수이다. `alListener3f`를 사용하여 설정한다.

>```c++
void Context::SetListenerPos(float x, float y, float z)
{
	alListener3f(AL_POSITION, x, y, z);
	dlog_print(DLOG_DEBUG, "ALContext", "listener:(%f, %f, %f)", x, y, z);
	ALenum ret = alGetError();
	if (ret != AL_NO_ERROR)
	{
		dlog_print(DLOG_ERROR, "ALContext", "alListener3f error:%d", ret);
	}
}
```

>* `Play`는 Context에 포함되어 있는 Source들을 각 위치를 고려하여 Play 하는 함수이다. `alSourcePlayv`는 Source ID 배열을 입력 받는데, `convertVecToArr`는 관리하고 있는 Source 객체로부터 Source ID를 얻어 배열로 만들어주는 함수이다. `Stop` 역시 같은 방법으로 구현할 수 있다.

>```c++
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
