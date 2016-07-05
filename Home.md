# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 1. 3D Audio Manager**

1. [개발 환경 구축](#head0)
1. [C++ 을 사용하여 기본 App 구조 만들기](#head1)
1. [3D Audio Manager 기능 설계](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-Manager-%EA%B8%B0%EB%8A%A5-%EC%84%A4%EA%B3%84)
1. [미디어 컨텐츠 API 시작하기](https://github.com/hereforu/tizen-multimedia-apps/wiki/%ED%83%80%EC%9D%B4%EC%A0%A0-%EB%AF%B8%EB%94%94%EC%96%B4-%EC%BB%A8%ED%85%90%EC%B8%A0-API)
1. [OpenAL 이란?](#head4)
1. [3D Audio Manager Model 구현](#head5)
1. [3D Audio Manager EFL 설계](https://github.com/hereforu/tizen-multimedia-apps/wiki/3D-Audio-EFL-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
1. [빌드 및 실행](#head7)


## <a name="head0"></a>개발 환경 구축
Tizen Native App을 개발하기 위해 가장 먼저 해야 할 일은 [Tizen SDK](https://developer.tizen.org/)를 download 받아 설치하여 개발 환경을 구축하는 것이다.  
* 참고 : [Tizen Native Applicaiton 개발 가이드](https://developer.tizen.org/sites/default/files/documentation/guide_to_developing_tizen_native_application_ko_1.pdf)

## <a name="head1"></a>C++ 을 사용하여 기본 App 구조 만들기
Tizen Native App을 만들기 위해 
App 구조는 MVC(Model, View, Controller) 구조이다.

## <a name="head3"></a>3D Audio Manager 기능 설계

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
	dlog_print(DLOG_DEBUG, "ALContext", "alGenBuffers id:%u", buffer);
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
```c++
void Source::GenerateSource(ALuint buffer)
{
	ALuint source;
	alGenSources(1, &source);
	dlog_print(DLOG_DEBUG, "ALContext", "alGenSources id:%u, buffer:%u", source, buffer);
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
> | AL_MAX_DISTANCE | source와 Listener의 최대거리 설정 |
> | AL_POSITION | source의 위치를 설정 |
> | AL_LOOPING | source의 반복재생 여부 |
> | AL_BUFFER | source와 buffer를 연결 |
>  ! AL_MAX_DISTANCE에대한 주의사항 추가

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

## <a name="head7"></a>빌드 및 실행
> [tizen-multimedia-apps/audiomanager/](https://github.com/hereforu/tizen-multimedia-apps/tree/master/audiomanager)

1. tizen-multimedia-apps/audiomanager/ 를 다운로드
1. tizen project를 생성
1. 다운받은 코드를 import
1. APP 실행