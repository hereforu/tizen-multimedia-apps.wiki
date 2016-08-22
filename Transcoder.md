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

>* `Demuxer::Create`에서는 `mediademuxer_create`를 통해 demuxer를 생성하고, EoS(End of Stream)와 Error Event를 받기 위한 Callback 함수를 `mediademuxer_set_eos_cb`와 `mediademuxer_set_error_cb`로 각각 등록한다. 위 과정이 성공하면 demuxing할 file을 `mediademuxer_set_data_source`를 통해 설정하고 `mediademuxer_prepare` 함수를 통해 demuxer 상태를 MEDIADEMUXER_STATE_IDLE에서 MEDIADEMUXER_STATE_READY로 변경한다.

> ```{.c++}
void Demuxer::Create(const char* srcfilename)
{
	int ret = MEDIADEMUXER_ERROR_NONE;
	if((ret = mediademuxer_create(&m_demuxer)) != MEDIADEMUXER_ERROR_NONE)
		throw_error_and_destroy_demuxer(m_demuxer, "fail to create demuxer: ", ret);
	if((ret = mediademuxer_set_eos_cb(m_demuxer, demuxer_eos_cb, (void*)this)) != MEDIADEMUXER_ERROR_NONE)
		throw_error_and_destroy_demuxer(m_demuxer, "fail to mediademuxer_set_eos_cb: ", ret);
	if((ret = mediademuxer_set_error_cb(m_demuxer, demuxer_error_cb, (void*)this)) != MEDIADEMUXER_ERROR_NONE)
		throw_error_and_destroy_demuxer(m_demuxer, "fail to mediademuxer_set_error_cb: ", ret);
	if((ret = mediademuxer_set_data_source(m_demuxer, srcfilename)) != MEDIADEMUXER_ERROR_NONE)
		throw_error_and_destroy_demuxer(m_demuxer, "fail to mediademuxer_set_data_source: ", ret);
	if((ret = mediademuxer_prepare(m_demuxer)) != MEDIADEMUXER_ERROR_NONE)
		throw_error_and_destroy_demuxer(m_demuxer, "fail to mediademuxer_prepare: ", ret);	
}
```

> 참고로 `throw_error_and_destroy_demuxer`는 함수 실행 결과가 _MEDIADEMUXER_ERROR_NONE_ 이 아니면 runtime error를 throw 하고 demuxer 객체를 destroy하는 macro이다.

> ```{.c++}
#define throw_error_and_destroy_demuxer(demuxer, msg, error_code)\
	{\
		if(demuxer)\
		{\
			mediademuxer_destroy(demuxer);\
			demuxer = NULL;\
		}\
		throw std::runtime_error(std::string(msg)+AppTool::ToString(error_code));\
	}\
```


>* demuxer가 _MEDIADEMUXER_STATE_READY_ 상태가 되면, 설정한 media file에 들어있는 track들에 대한 정보를 얻을 수 있다. `mediademuxer_get_track_count`를 통해서 track 개수를 얻을 수 있고, `mediademuxer_get_track_info`를 통해서 각 track의 media_format_h를 얻을 수 있다. 획득한 medai_format_h는 반드시 `media_format_unref`를 통해서 reference count를 줄여줘야 한다.

> ```{.c++}
void Demuxer::ExtractTrackinfo()
{
	int trackcount = 0;
	iferror_throw(mediademuxer_get_track_count(m_demuxer, &trackcount), "fail to mediademuxer_get_track_count: ");
	for(int i= 0; i < trackcount; ++i)
	{
		TrackForDemuxer track;
		iferror_throw(mediademuxer_get_track_info(m_demuxer, i, &track.info.fmt), "fail to mediademuxer_get_track_info: ");
		media_format_type_e formattype;
		int ret = MEDIA_FORMAT_ERROR_NONE;
		if((ret = media_format_get_type(track.info.fmt, &formattype))== MEDIA_FORMAT_ERROR_NONE)
		{
			switch(formattype)
			{
				case MEDIA_FORMAT_VIDEO:
					m_videotrackindex = i;
					m_tracks.push_back(track);
					break;
				case MEDIA_FORMAT_AUDIO:
					m_audiotrackindex = i;
					m_tracks.push_back(track);
					break;
				default:
					dlog_print(DLOG_ERROR, "Demuxer", "unsupportive type (%d)", (int)formattype);
					break;
			}
		}
		else
		{
			dlog_print(DLOG_ERROR, "Demuxer", "fail to media_format_get_type (%d)", ret);
		}
	}
}
```

>* Track에 대한 정보를 얻었다면 demuxing을 통해 얻고자 하는 sample의 track을 선택하고 `mediademuxer_start`를 통해 _MEDIADEMUXER_STATE_RUNNING_ 상태로 만들어준다.

> ```{.c++}
void Demuxer::Start()
{
	//in this sample code, we support only one video track and one audio track!
	if(m_videotrackindex != -1)
		iferror_throw(mediademuxer_select_track(m_demuxer, m_videotrackindex), "fail to mediademuxer_select_track for video: ");
	if(m_audiotrackindex != -1)
		iferror_throw(mediademuxer_select_track(m_demuxer, m_audiotrackindex), "fail to mediademuxer_select_track for audio: ");
	iferror_throw(mediademuxer_start(m_demuxer), "fail to mediademuxer_start: ");
}
```

>* _MEDIADEMUXER_STATE_RUNNING_ 상태에서는 선택한 track을 구성하는 packet들을 `mediademuxer_read_sample`를 통해 순차적으로 읽을 수 있다. 이때 주의할 점은 마지막 packet에 EOS flag가 설정되어 있지 않다는 것이다. 참고로 EOS callback은 마지막 packet을 읽고나면 발생한다. 마지막 packet에 EOS flag를 설정하고자 한다면 `media_packet_set_flags`를 통해서 설정 가능하다. 

> ```{.c++}
int Demuxer::read_sample(int track_index, media_packet_h* packet)
{
   *packet = NULL;
   return mediademuxer_read_sample(m_demuxer, track_index, packet);        
}
```

>* demuxing을 중지하고자 하면 `mediademuxer_stop`을 호출하여 다시 _MEDIADEMUXER_STATE_READY_ 상태로 만들어 주면 된다. 선택했던 track 은 `mediademuxer_unselect_track`를 통해서 다시 선택해제 한다. unselect를 하지 않게 되면 `mediamuxer_unprepare`를 실패하게 된다. 

> ```{.c++}
void Demuxer::Stop()
{
	iferror_throw(mediademuxer_stop(m_demuxer), "fail to mediademuxer_stop: ");
	if(m_videotrackindex != -1)
		iferror_throw(mediademuxer_unselect_track(m_demuxer, m_videotrackindex), "fail to mediademuxer_unselect_track for video: ");
	if(m_audiotrackindex != -1)
		iferror_throw(mediademuxer_unselect_track(m_demuxer, m_audiotrackindex), "fail to mediademuxer_unselect_track for audio: ");
}
```

>* demuxer  사용이 완료되면 unprepare, destroy과정을 통해 사용했던 모든 자원을 반환한다.
> ```{.c++}
void Demuxer::Destroy()
{
	if(m_demuxer == NULL)
		return;
	for(int i= 0; i < m_tracks.size(); ++i)
	{
		if(m_tracks[i].info.fmt)
			media_format_unref(m_tracks[i].info.fmt);
	}
	m_tracks.clear();
	mediademuxer_unset_eos_cb(m_demuxer);
	mediademuxer_unset_error_cb(m_demuxer);
	//if ready state
	mediademuxer_unprepare(m_demuxer);
	mediademuxer_destroy(m_demuxer);
	m_demuxer = NULL;
}
```

* Muxer 구현

> [muxer.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/muxer.h)
> [muxer.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/muxer.cpp)
> ```{.c++}
class Muxer
{
public:
	Muxer();
	~Muxer();

	void Create(const char* dstfilepath, mediamuxer_output_format_e format);
	void Destroy();

	int AddTrack(media_format_h media_format);
	void CloseTrack(int track_index);

	void Start();
	bool WriteSample(int track_index, media_packet_h sample);
	void Stop();

private:
	mediamuxer_h m_muxer;
	std::string m_dstfilename;
};
```

## <a name="build"></a>빌드 및 실행

