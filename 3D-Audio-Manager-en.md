# <img src="https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png" width="50%">

##Making A Multimedia Native App - 2. 3D Audio Manager

1. [Application Overview](#brief)
1. [Views](#views)
1. [OpenAL](#openal)
1. [Application of OpenAL](#model)
1. [3D Audio Manager UI Implementation](#efl)

## <a name="brief"></a> Overview of 3D Audio Manager Application 

3D Audio Manager Application modifies and distorts input audio so that they sound as though they come from a 3-dimensional space. Audio sources can be placed up to five different locations. Audio from Listener or .WAV files in the device are used for input.

This is a good application example of  OpenAL in the native Tizen environment. 

## <a name="views"></a> Views

* MainView: In this view, Listener and Sources are placed in 3D space.

> [mainview.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/mainview.h)
> [mainview.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/mainview.cpp)

* SrcSelectionView: .WAV file is selected for source.

> [srcselectionview.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/inc/srcselectionview.h)
> [srcselectionview.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/audiomanager/src/srcselectionview.cpp)

Clicking on the button at the bottom of MainView allows selecting .WAV files for source in the device.
After source files have been selected, MainView displays buttons for each source file.

The user can place and relocate each source within the room. The location of the source and listener can be exchanged dragging icons.

![photo_views](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/audio_views.png)


## <a name="openal"></a>OpenAL
####1. OpenAL is a cross-platform 3D audio effects library for audio applications.

####2. Three Elementary Objects in OpenAL
  1. Buffers, Sources, and a Listener
    * Buffer
      * Buffer is an object that contains PCM data
    * Source
      * A source can be placed within 3D space
      * This is a unit of audio playback.
      * Source is directly channelled to Buffer for service.
    * Listener
      * Only one Listener can exist at a time.
      * The relative placement of Listener and Source in 3D space Source affects the sound that reaches Listener.  

####3. Features of OpenAL
  1. Requires more than one device 
  2. More than one Context is required for each device.
  3. For each Context, one Listener and more than one Source are required .
  4. More than one Buffer has to be linked to each Source.
  5. A Buffer can be shared by any Context; A Buffer does not belong to any specific Context.

<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/openal.png" width="60%">


For more details on OpenAL, refer to the following links:
[OpenAL Programmer's Guide](https://www.openal.org/documentation/OpenAL_Programmers_Guide.pdf)

[OpenAL 1.1 Specification and Reference](https://www.openal.org/documentation/openal-1.1-specification.pdf)


## <a name="model"></a> Application of 3D OpenAL 

* Implementing Buffer

> The Buffer class creates Buffer objectss by reading in PCM data from a .WAV file.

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

>* The GenerateBuffer function takes a .WAV file for input and parses it. It is possible to play back mono audio, so if the audio is mono, a Buffer object is created.  For demonstration, exception handling parts have been omitted in the sample code. Errors can be checked through alGetError, through which exceptions can be easily handled.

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

>>* `parseWave` opens the specified input .WAV file and parses it for further exploitation.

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

>>>* `readRiffHeader` verifies if the file content starts with a `RIFFWAVE` tag.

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

>>>* `readwaveformat_and_get_chunksize` checks the integrity of file format by inspecting the "fmt" tag, sample rate, and bits-per-sample data.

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

>>>* `readwavedatainfo_and_get_wavefilesize` identifies the PCM data region within the file. It searches for the "data" tag and returns the PCM data chunk size.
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

>>* The function 'readPCM' reads PCM data by the amount of data chunk size and stores it in 'm_waveBuf'.

>>* `alGenBuffers` creates a Buffer object and creates 'alBufferData', which copies the PCM data stored in 'm_waveBuf' to the buffer.

* Implementing Source

> Source class creates a Source object linked to a Buffer object.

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

>>* `GenerateSource` creates Source objects through `algenSources` and links them to Buffer objects. It also determines a few basic properties used in Application.  `AL_MAX_DISTANCE` is set for distance normalization within the 3D space room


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

>>* The function `SetSourcePos` is used to specify the location of a Source object within the given 3D space. It uses `AL_POSITION` of `alSource3f` in OpenAL to achieve this goal.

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

* Implementing Context

> The Context class places Listener and Source objects within the given 3D space room and mixes audio sources that reflect their relative locations.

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


>* The function `Create` generates a Device object and a Context object for initializing OpenAL.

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
| alcOpenDevice() | This opens the default Device. |
| alcCreateContext() | This creates a Context object used in the Default Device. |
| alcMakeContextCurrent() | This activates the created Context object. |


>* Source objects are managed through list, so `Push` and `Pop` functions are available for use.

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

>* The function `SetListenerPos` is called when specifying the location of a given Listener object in the 3D space room.  `alListener3f` is exploited to accomplish this.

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

>* The function `Play` reflects the relative placement of each Source object within the given Context during playback. Source ID array is sent to `alSourcePlayv` function

>* The function `convertVecToArr` takes the ID of each managed Source object and produces an array of Source object IDs. The funciton `Stop` can be implemented in a similar fashion.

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

## <a name="efl"></a>3D Audio Manager UI Implementation

***

### EFL (Enlightenment Foundation Libraries)
The Tizen Native API is built on Enlightenment Foundation Libraries, which is a collection of various libraries.

Refer to the following links for details:
* [Tizen Native Applicaiton Developer's Guide](https://developer.tizen.org/sites/default/files/documentation/guide_to_developing_tizen_native_application_ko_1.pdf)
* [EFL API References](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__EFL__Group.html)

![](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.tutorials/html/images/efl_libraries.png)

Libraries in the higher level refer to libraries lower to them. So, the library Elementary refers to all of the other libraries, which are lower than Elementary. Similarly, the library Ecore is dependent on Evas, Eet, and Eina.


* Eina: Data structure library for EFL. 
* Edje: Functionalities for GUI implementation.
* Ecore: System-level features library (e.g., main loop, timer, event, connection, IPC, threads, etc.)
* Evas: Features to support canvas drawing. Image rendering, rectangles, lines, text are displayed through Evas. 
* Elementary: Widget toolket library, buttons, list, labels, and the like are provided.

***

### Source Code

#### Header Files

| Header | Description |
| ------ | ----------- |
| audioroom | Listener and Source objects are created. Features related to placement and events are provided. |
| buttonpack | Buttons for Source objects are created and pertinent data are provided. |
| listenerinroom | Listener objects are created within audio room. |
| mainview | This is responsible for main application view and its design, namely, placement of objects on screen and their events. |
| objectinroom | Features related to placing objects and their representations |
| sourceinroom | Source objects are created and their info is provided. |
| srcselectionview | This provides an environment where source objects can be selected from media content. |
| view | This provides UI-related basic features in the application. |





#### AudioRoom
> AudioRoom object is a Room object that contains a Listener and Source objects. 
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
| evas_object_rectangle_add() | This function creates rectangle objects within an Evas object box. |
| evas_object_size_hint_weight_set() | This specifies weight to Evas object sizes. |
| evas_object_size_hint_aligh_set() | This specifies the array of Evas objects. |
| evas_object_color_set() | This specifies the color of Evas objects. |
| evas_object_repeat_events_set() | This specifies the repeatition setting for Evas objects. |
| elm_box_pack_end() | This adds an m_eventrect object to a specified box object. |
| elm_gesture_layer_add() | This creates a new gesture layer object. |
| elm_gesture_layer_attach() | This inserts an Evas object to the given gesture layer. |
| evas_object_show() | This puts the given Evas object on screen. |
| evas_object_event_callback_add() | This registers event callback functions. |
| elm_gesture_layer_cb_set() | This registers callback functions that get notified for changes to gesture state. |
| Create() | This creates Source objects for selected data. |



> Reference: [Tizen Native API : Gesture layer](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__Elm__Gesture__Layer.html)




***

#### 3D Audio Manager Application Main View

<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/main_page.png" width="30%">

>A Listener object is placed above the Room object.
At the lower screen there is the playback, stop, add, finish buttons.


* ```BTPackParam```: This is a struct containing the file name, icon address, and callback functions for the specified object.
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
Each button makes calls to callback functions in the following order:
* ```clicked_play_cb```: Plays back the Source object
* ```clcicked_stop_cb```: Stops the current playback 
* ```clcicked_srcsel_cb```: Selects a Source object
* ```clcicked_exit_cb```: Exits the application

***

#### Source Election View

> Up to five sources can be selected at a time.

<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/genlist_page.png" width="30%">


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
| elm_check_add() | Check object is added. |
| elm_object_style_set() | Widget style is specified. |
| elm_check_state_set() | The on/off state of the given Check object is specified. |
| evas_object_smart_callback_add() | The callback function ```src_selected_cb``` for events is registered. |



***

#### After Selecting Source 

> Buttons appear on screen after Source objects have been selected.
Clicking on the 'Add' button places the specified Source object in Room.  :arrow_right:  ```void ObjectinRoom::Show()```

Clicking the button again puts the Source object out of Room. :arrow_right: ```void ObjectinRoom::Hide()```

<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/selected_source_page.png" width="30%">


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

* ```sourcebtn_params``` : This is a vector struct containing info for the Source button.
* ```AddPacksHorizontally()``` : This displays the currently selected Source objects.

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
| elm_config_scale_get() | This fetches the default scale value. |
| elm_image_add() | This adds a new image to the specified parent. |
| evas_object_evas_get() | This fetches the Evas canvas that contains the specified object. |
| app_get_resource_path() | This fetches the absolute path of the resource directory. |
***

#### Listener & Source Object Placing

> Operation of OpenAL can be verified by freely moving Listener and Source objects within Room.


<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/position_page.png" width="30%">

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
| GetListenerPos() | Fetches the location of Listener. |
| GetPosofSourceinRoom | Fetches the location of Source in Room. |
| convertrelativepos() | Converts the given absolute coordinates to relative coordinates. |
| LocateListener() | Specifies the location of the given Listener object. |
| LocateSource() | Specifies the location of the given Source object. |
| ResetSource() | Initializes the Source object.  |
| PushSource() | Adds Source to the Room object. |
***
