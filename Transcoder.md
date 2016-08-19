# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 3. Transcoder**

1. [Application 개요](#brief)
1. [화면 구현](#views)
1. [Transcoder Model 구현](#model)
1. [Media Demuxer-Media Codec-Media Muxer 활용](#engine)
1. [빌드 및 실행](#build)  

## <a name="brief"></a>Application 개요
Transcoder Application은 단말에 저장되어 있는 동영상 중 하나를 선택하면 
* video codec
* video resolution
* audio codec

을 변경하여 새로운 동영상을 만들어 주는 기능을 수행한다. 

개발자는 Transcoder Application을 통해 Tizen 3.0에 새롭게 추가된 Media Demuxer와 Media Muxer 사용법뿐만 아니라, Media Codec, Media Transformer의 활용 예도 확인할 수 있다. 

## <a name="views"></a>화면 구현


## <a name="model"></a>Transcoder Model 구현

## <a name="engine"></a>Media Demuxer-Media Codec-Media Muxer 활용

* Demuxer 구현

> [demuxer.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/demuxer.h)
> [demuxer.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/demuxer.cpp)
> ```{.c++}
class Demuxer
{
public:
	Demuxer();
	~Demuxer();
	void Create(const char* srcfilename);
	void Destroy();
	void Start();
	bool ReadSeample(int track_index, media_packet_h* packet);
	bool IsEoS(int track_index);
	void Stop();
	unsigned int GetNumTracks();
	media_format_h GetMediaFormat(int track_index);
	bool GetVideoDecInfo(CodecInfo& vdec);
	bool GetAudioDecInfo(CodecInfo& adec);
	int GetVideoTrackIndex();
	int GetAudioTrackIndex();
private:	
	...
};
```

* 

## <a name="build"></a>빌드 및 실행

