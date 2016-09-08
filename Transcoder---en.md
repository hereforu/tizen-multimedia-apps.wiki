# <img src="https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png" width="50%">

##Making A Multimedia Native App - 3. Transcoder

1. [Overview of Transcoder Application](#brief)
1. [Views](#views)
1. [Using Media Demuxer, Media Codec, Media Muxer](#engine)
1. [Transcoding](#transcoding)


## <a name="brief"></a>Overview of Transcoder Application
Transcoder Application takes a multimedia file as input from the device and modifies  
* video codec
* video resolution
* audio codec

in order to write a new multimedia file. 


Through Transcoder Application, developers can view usage examples of Media Demuxer and Media Muxer, which have been newly added in Tizen 3.0, as well as Media Codec and Media Transformer, introduced in Tizen 2.4.


## <a name="views"></a>Views

* VideoListView: Transcoding Source File Selection

> [VideoListView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/videolistview.h)
> [VideoListView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/videolistview.cpp)

* InfoView: Properties view for the selected video file

> [InfoView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/infoview.h)
> [InfoView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/infoview.cpp)


* OptionView:Transcoding Option Selection View

> [OptionView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/optionview.h)
> [OptionView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/optionview.cpp)

![transcoder views](https://github.com/hereforu/tizen-multimedia-apps/raw/master/Wiki%20Images/views.png)

## <a name="engine"></a>Application of Media Demuxer, Media Codec, Media Muxer

* Implementing Demuxer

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

>* `Demuxer::Create` constructs a demuxer using `mediademuxer_create` and registers callback functions that take EoS(End of Stream) and Error Events as `mediademuxer_set_eos_cb` and `mediademuxer_set_error_cb`, respectively. Afterwards, demuxed files are specified through `mediademuxer_set_data_source` and the state of the demuxer is changed from MEDIADEMUXER_STATE_IDLE to MEDIADEMUXER_STATE_READY using the `mediademuxer_prepare` function.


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

>  `throw_error_and_destroy_demuxer` is a macro that throws runtime error and destroys the demuxer object if the function fails to return return _MEDIADEMUXER_ERROR_NONE_.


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

>* Once the demuxer state is set to _MEDIADEMUXER_STATE_READY_, information on the tracks of the media file can be fetched. The number of tracks can be obtained with `mediademuxer_get_track_count`  and media format for each track (as media_format_h) with `mediademuxer_get_track_info`.  The fetched variable medai_format_h has to be processed with `media_format_unref` to maintain reduced reference count.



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

>* Once track data has been obtained, tracks for demuxing are specified and the state is changed to _MEDIADEMUXER_STATE_RUNNING_ by calling `mediademuxer_start`.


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


>* When the state is _MEDIADEMUXER_STATE_RUNNING_, the packets that consist the selected tracks can be read sequentially through `mediademuxer_read_sample`. Note that the final packet is not marked with the EOS flag but EOS callback is made after the last packet is read. Tagging a packet with an EOS flag is accomplished with `media_packet_set_flags`.

> ```{.c++}
int Demuxer::read_sample(int track_index, media_packet_h* packet)
{
   *packet = NULL;
   return mediademuxer_read_sample(m_demuxer, track_index, packet);        
}
```

>* Demuxing can be stopped by calling `mediademuxer_stop`to set the state as _MEDIADEMUXER_STATE_READY_. The selected track is deselected through `mediademuxer_unselect_track`. Without deselection,  `mediamuxer_unprepare` cannot be performed.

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

>* Once demuxer session is completed, the reserved resources for the demuxer are released.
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

* Implementing Muxer 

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

>* Using a muxer starts with creating a muxer object. At `Muxer::Create`, a muxer can be created by calling `mediamuxer_create` and the output file format and name are specified with `mediamuxer_set_data_sink`. Note that the file name must not be stored in the local memory because the platform does not permit allocation of additional memory for this purpose. Under Tizen 3.0, the following formats are supported.

> ```{.c++}
typedef enum {
	MEDIAMUXER_CONTAINER_FORMAT_MP4 = MEDIA_FORMAT_CONTAINER_MP4,	/**< The mediamuxer output format is MP4 container */
	MEDIAMUXER_CONTAINER_FORMAT_3GP = MEDIA_FORMAT_CONTAINER_3GP,	/**< The mediamuxer output format is 3GP container */
	MEDIAMUXER_CONTAINER_FORMAT_WAV = MEDIA_FORMAT_CONTAINER_WAV,	/**< The mediamuxer output format is WAV container */
	MEDIAMUXER_CONTAINER_FORMAT_AMR_NB = MEDIA_FORMAT_AMR_NB,	/**< The mediamuxer output format is ARM_NB container */
	MEDIAMUXER_CONTAINER_FORMAT_AMR_WB = MEDIA_FORMAT_AMR_WB,	/**< The mediamuxer output format is AMR_WB container */
	MEDIAMUXER_CONTAINER_FORMAT_AAC_ADTS = MEDIA_FORMAT_CONTAINER_AAC_ADTS	/**< The mediamuxer output format is AAC_ADTS container */
} mediamuxer_output_format_e;
```


> ```{.c++}
void Muxer::Create(const char* dstfilepath, mediamuxer_output_format_e format)
{
	m_dstfilename = dstfilepath;
	iferror_throw(mediamuxer_create(&m_muxer), "fail to mediamuxer_create");
	int ret = MEDIAMUXER_ERROR_NONE;
	if((ret = mediamuxer_set_data_sink(m_muxer, const_cast<char*>(m_dstfilename.c_str()), format))!= MEDIAMUXER_ERROR_NONE)
	{
		mediamuxer_destroy(m_muxer);
		m_muxer = NULL;
		throw std::runtime_error("fail to mediamuxer_set_data_sinkr");
	}
}
```

>* Once a muxer object is created, audio and video tracks are added using `mediamuxer_add_track` and the format of each track has to be specified as shown below using `media_format` functions. In this sample app, format information is provided by the video/audio encoder.


> ```{.c++}
//note that you should add error handling codes for each media_format function calls
media_format_h video_fmt;
int ret = media_format_create(&video_fmt);
ret = media_format_set_video_mime(video_fmt, MEDIA_FORMAT_H264_SP);	
ret = media_format_set_video_width(video_fmt, 640);
ret = media_format_set_video_height(video_fmt, 480);
ret = media_format_set_video_avg_bps(video_fmt, 256000);
ret = media_format_set_video_max_bps(video_fmt, 256000);
```

> ```{.c++}
int Muxer::AddTrack(media_format_h media_format)
{
	int index = -1;
	iferror_throw(mediamuxer_add_track(m_muxer, media_format, &index), "fail to mediamuxer_add_track");
	return index;
}
```

>* Once tracks have been successfully added, muxing can start. The muxer state is set to _MEDIA_MUXER_READY_STATE_ by calling `mediamuxer_prepare`, followed by calling `mediamuxer_start` to change the state to _RUNNING_. Unlike Media Demuxer, only 'start' operation can be performed when the muxer is in the state _MEDIA_MUXER_READY_STATE_. Once `mediamuxer_prepare` is successfully performed, `mediamuxer_start` can be called immediately.


> ```{.c++}
void Muxer::Start()
{
	iferror_throw(mediamuxer_prepare(m_muxer), "fail to mediamuxer_prepare");
	int ret = MEDIAMUXER_ERROR_NONE;
	if((ret = mediamuxer_start(m_muxer))!= MEDIAMUXER_ERROR_NONE)
	{
		mediamuxer_unprepare(m_muxer);
		m_muxer = NULL;
		throw std::runtime_error("fail to mediamuxer_start");
	}
}
```

>* If the muxer is in the state _MEDIA_MUXER_RUNNING_STATE_, then packets can be written. A muxer does not encode video/audio but performs only multiplexing while not changing anything about the container formats. A muxer only inserts encoded packets using Media Codec.


> ```{.c++}
bool Muxer::WriteSample(int track_index, media_packet_h sample)
{
	int ret = MEDIAMUXER_ERROR_NONE;
	if((ret = mediamuxer_write_sample(m_muxer, track_index, sample))!= MEDIAMUXER_ERROR_NONE)
	{
		dlog_print(DLOG_ERROR, "Muxer", "fail to mediamuxer_write_sample:%d", ret);
		return false;
	}
	return true;
}
```

>* After packets have been all written, the resources are released in the reverse order of creating them as: `mediamuxer_stop`-> `mediamuxer_unprepare` -> `mediamuxer_destroy`


* Implementing Codec

> [codecbase.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/codecbase.h)
> [codecbase.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/codecbase.cpp)

> [videodecoder.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/videodecoder.h)
> [videodecoder.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/videodecoder.cpp)

> [videoencoder.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/videoencoder.h)
> [videoencoder.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/videoencoder.cpp)

> [audiodecoder.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/audiodecoder.h)
> [audiodecoder.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/audiodecoder.cpp)

> [audioencoder.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/audioencoder.h)
> [audioencoder.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/audioencoder.cpp)

>* The codec has been implemented based on [tizen media codec](https://developer.tizen.org/development/api-references/native-application?redirect=/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__MEDIA__CODEC__MODULE.html). The video/audio encoder/decoder was implemented with CodecBase as base class as illustrated below.

> ![codec structure](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/codec_structure.png)

> ```{.c++}
class CodecBase
{
public:
	CodecBase();
	virtual ~CodecBase();
	void Create(const CodecInfo& codecinfo);
	void Destroy();
	bool GetPacket(media_packet_h& packet);
	bool InsertPacket(media_packet_h packet);
	bool IsEoS();
        ...
};
```

>* Codec is more complex than demuxer/muxer; the complexity starts from when a codec object is created and its basic properties are specified.

>> 1. A codec object is first created by calling `mediacodec_create` and the handle is received.

>> 1. The codec is configured with `mediacodec_set_codec`. Options available in Tizen codec are detailed in [here](https://developer.tizen.org/development/api-references/native-application?redirect=/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__MEDIA__CODEC__MODULE.html#ga2e7775fb3609e4349c742b1d9eb5febc).

>> 1. Pertinent paramenters for the selected codec are specified. An audio decoder object is configured with `mediacodec_set_adec_info` whereas an audio encoder is set with `mediacodec_set_aenc_info`.  A video decoder and a video encoder are set using `mediacodec_set_vdec_info` and `mediacodec_set_venc_info` respectively.

>> 1. Essential callback functions are configured as follows. First,  `mediacodec_set_eos_cb` and `mediacodec_set_error_cb` are set up in order to take notifications for EOS and errors. The callback function `mediacodec_set_input_buffer_used_cb` is called when all of the input packets have been exhausted. Once a set of packets have been all used, the packets are destroyed for efficient memory use. The encoding/decoding results are received through the callback function specified with  `mediacodec_set_output_buffer_available_cb`. Note that the packet passed through the callback function is not the output packet, and the output has to be collected using `mediacodec_get_output` at the point when the callback function is called.



>> 1. After 'prepare', packet encoding/decoding is ready for execution.

> ```{.c++}
//callback functions declaration
static void mc_input_buffer_used_cb(media_packet_h pkt, void *user_data);
static void mc_output_buffer_available_cb(media_packet_h pkt, void *user_data);
static void mc_error_cb(mediacodec_error_e error, void *user_data);
static void mc_eos_cb(void *user_data);
```

> ```{.c++}
typedef struct _VDecInfo
{
	mediacodec_codec_type_e codecid;
	int width;
	int height;
}VDecInfo;
typedef struct _VEncInfo
{
	mediacodec_codec_type_e codecid;
	int width;
	int height;
	int fps;
	int target_bits;
}VEncInfo;
typedef struct _ADecInfo
{
	mediacodec_codec_type_e codecid;
	int samplerate;
	int channel;
	int bit;
}ADecInfo;
typedef struct _AEncInfo
{
	mediacodec_codec_type_e codecid;
	int samplerate;
	int channel;
	int bit;
	int bitrate;
}AEncInfo;
typedef union _CodecInfo
{
	VDecInfo vdec;
	VEncInfo venc;
	ADecInfo adec;
	AEncInfo aenc;
}CodecInfo;
void CodecBase::Create(const CodecInfo& codecinfo)
{
	iferror_throw(mediacodec_create(&m_mediacodec), "fail to create mediacodec_create");
	if(create(m_mediacodec, codecinfo) == false)//this function should be defined in each derived class
		throw_error_and_destroy_codec(m_mediacodec, "fail to create specific codec", 0)
	int ret = MEDIACODEC_ERROR_NONE;
	if((ret = mediacodec_set_eos_cb(m_mediacodec, mc_eos_cb, (void*)this)) != MEDIACODEC_ERROR_NONE)
		throw_error_and_destroy_codec(m_mediacodec, "fail to mediacodec_set_eos_cb", ret);
	if((ret = mediacodec_set_error_cb(m_mediacodec, mc_error_cb, (void*)this)) != MEDIACODEC_ERROR_NONE)
		throw_error_and_destroy_codec(m_mediacodec, "fail to mediacodec_set_error_cb", ret);
	if((ret = mediacodec_set_input_buffer_used_cb(m_mediacodec, mc_input_buffer_used_cb, (void*)this)) != MEDIACODEC_ERROR_NONE)
		throw_error_and_destroy_codec(m_mediacodec, "fail to mediacodec_set_input_buffer_used_cb", ret);
	if((ret = mediacodec_set_output_buffer_available_cb(m_mediacodec, mc_output_buffer_available_cb, (void*)this)) != MEDIACODEC_ERROR_NONE)
		throw_error_and_destroy_codec(m_mediacodec, "fail to mediacodec_set_output_buffer_available_cb", ret);
	if((ret = mediacodec_prepare(m_mediacodec)) != MEDIACODEC_ERROR_NONE)
		throw_error_and_destroy_codec(m_mediacodec, "fail to mediacodec_prepare", ret);
}
```

> ```{.c++}
//an example of specific codec creation
bool VideoDecoder::create(mediacodec_h mediacodec, const CodecInfo& codecinfo)
{
	int ret = MEDIACODEC_ERROR_NONE;
	if((ret = mediacodec_set_codec(mediacodec, codecinfo.vdec.codecid, MEDIACODEC_DECODER|MEDIACODEC_SUPPORT_TYPE_SW)) != MEDIACODEC_ERROR_NONE)
	{
		dlog_print(DLOG_ERROR, "CodecBase", "fail to mediacodec_set_codec [%d]", ret);
		return false;
	}
	if((ret = mediacodec_set_vdec_info(mediacodec,
			codecinfo.vdec.width, codecinfo.vdec.height)) != MEDIACODEC_ERROR_NONE)
	{
		dlog_print(DLOG_ERROR, "CodecBase", "fail to mediacodec_set_vdec_info [%d]", ret);
		return false;
	}
	return true;
}
```

>* Packets to encode/decode are pushed in sequence.

> ```{.c++}
bool CodecBase::InsertPacket(media_packet_h packet)
{
	int ret = mediacodec_process_input(m_mediacodec, packet, 1000);
	if(ret != MEDIACODEC_ERROR_NONE)
	{
		dlog_print(DLOG_ERROR, "CodecBase", "fail to mediacodec_process_input %d [%s]", ret, getname());
		return false;
	}
	return true;
}
```

>* At this point, `mc_input_buffer_used_cb`, `mc_output_buffer_available_cb` callback functions configured at object creation are handled until an EOS or an error is detected.

>> As explained above, the callback funciton `mc_input_buffer_used_cb` is called when the input packets are no longer used in the codec. After the callback funciton is called, the existing packets are destroyed.

>> ```{.c++}
void CodecBase::handle_input_buffer_used(media_packet_h pkt)
{
	media_packet_destroy(pkt);
}
//callback function
void CodecBase::mc_input_buffer_used_cb(media_packet_h pkt, void *user_data)
{
	CodecBase* codec = (CodecBase*)user_data;
	codec->handle_input_buffer_used(pkt);
}
```


>> The callback function `mc_output_buffer_available_cb` is called after the output packets have been generated, which are ready for exploitation. In our sample code, the packets are turned to a file and inserted to an output queue.  


>> ```{.c++}
void CodecBase::handle_output_buffer_available(media_packet_h pkt)
{
	media_packet_h output_buf = NULL;
	int ret = mediacodec_get_output(m_mediacodec, &output_buf, 0);
	if(ret != MEDIACODEC_ERROR_NONE)
	{
		dlog_print(DLOG_ERROR, "CodecBase", "fail to mediacodec_get_output %d [%s]", ret, getname());
	}
	pushpacket_to_outputqueue(output_buf);
}
//callback function
void CodecBase::mc_output_buffer_available_cb(media_packet_h pkt, void *user_data)
{
	CodecBase* codec = (CodecBase*)user_data;
	codec->handle_output_buffer_available(pkt);
}
```

> * After finishing encoding/decoding, `mediacodec_unprepare` is called followed by `mediacodec_destroy` to release resources.

## <a name="transcoding"></a>Transcoding

> [transcodingengine.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/transcodingengine.h)
> [transcodingengine.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/src/transcodingengine.cpp)
> ```{.c++}
class TranscodingEngine
{
public:
	enum
	{
		DEMUX_COUNTER = 0,
		DECODE_COUNTER,
		ENCODE_COUNTER,
		MAX_COUNTER
	};
	enum
	{
		VIDEO_DECODER = 0,
		VIDEO_ENCODER,
		AUDIO_DECODER,
		AUDIO_ENCODER,
		MAX_CODEC,
	};
	TranscodingEngine();
	~TranscodingEngine();
	void Destroy();
	void Transcoding(const char* srcfilename, unsigned int duration, const CodecInfo& venc, const CodecInfo& aenc);
	void Cancel();
	double GetProgress();
	const char* GetDstFileName();
	bool IsCanceled();
private:
	...
private:
	Demuxer* m_demuxer;
	Muxer* m_muxer;
	ImageResizer* m_resizer;
	CodecBase* m_codec[MAX_CODEC];
        ...
};
```

>* Our TranscodingEngine class uses all of the features of demuxer, muxer, codec, and image transform but it allows only transcoding and canceling to external callers.

>* To start transcoding, the source file name `srcfilename` and video/audio encoder information of `CodecInfo venc/aenc` have to be configured beforehand. The video/audio encoder info is as follows:
> ```{.c++}
typedef struct _VEncInfo
{
	mediacodec_codec_type_e codecid;
	int width;
	int height;
	int fps;
	int target_bits;
}VEncInfo;
typedef struct _AEncInfo
{
	mediacodec_codec_type_e codecid;
	int samplerate;
	int channel;
	int bit;
	int bitrate;
}AEncInfo;
```

>* The transcoder function takes the info above and creates objects of demuxer, muxer, codec, and image_resizer by callingthe prepare function. Any error in creating the objects throws a run-time exception and exits the transcoder function. 

> ```{.c++}
void TranscodingEngine::prepare(const char* srcfilename, unsigned int duration, const CodecInfo& venc, const CodecInfo& aenc)
{
	m_dstfilename = generatedstfilename(srcfilename);
	create_demuxer(srcfilename);
	CodecInfo option[MAX_CODEC];
	option[VIDEO_ENCODER] = venc;
	option[AUDIO_ENCODER] = aenc;
	fill_and_get_codec_info(option[VIDEO_DECODER], option[AUDIO_DECODER], option[VIDEO_ENCODER], option[AUDIO_ENCODER]);
	for(int i = 0; i < MAX_CODEC; ++i)
		create_codec(i, option[i]);
	create_muxer(srcfilename);
	if(option[VIDEO_ENCODER].venc.width != option[VIDEO_DECODER].vdec.width || option[VIDEO_ENCODER].venc.height != option[VIDEO_DECODER].vdec.height)
		create_resizer(option[VIDEO_ENCODER].venc.width, option[VIDEO_ENCODER].venc.height);
}
```

>>* The `generatedstfilename` function appends the suffix "_trans" at the end of the source file name and uses it for the output file to store in the same directory so that files can be readily browsed. If a file already exists in the intended name, serial numbers are appended to the string "_trans".



>>* The function `create_demuxer` creates a demuxer object already explained and assigns it to a member variable. It uses auto_ptr so as to prevent memory leak in case an exception is thrown during object creation. If no exception has been thrown, auto_ptr is released and the created object is assigned to the member variable and this completes object creation. 



>> ```{.c++}
void TranscodingEngine::create_demuxer(const char* srcfilename)
{
	std::auto_ptr<Demuxer> demuxer(new Demuxer);
	demuxer->Create(srcfilename);
	demuxer->ExtractTrackinfo();
	m_demuxer = demuxer.release();
}
```

>>* The functions of `create_muxer`, `create_resizer`, `create_codec` all create and initialize objects ready to be used.


>> ```{.c++}
void TranscodingEngine::create_codec(int codectype, const CodecInfo& codecinfo)
{
	CodecBase* p = NULL;
	switch(codectype)
	{
		case VIDEO_DECODER:
			p = (CodecBase*)new VideoDecoder;
			break;
		case VIDEO_ENCODER:
			p = (CodecBase*)new VideoEncoder;
			break;
		case AUDIO_DECODER:
			p = (CodecBase*)new AudioDecoder;
			break;
		case AUDIO_ENCODER:
			p = (CodecBase*)new AudioEncoder;
			break;
		default:
			throw std::runtime_error("invalid codec type");
			break;
	}
	std::auto_ptr<CodecBase> codec(p);
	codec->Create(codecinfo);
	m_codec[codectype] = codec.release();
}
```

>> ```{.c++}
void TranscodingEngine::create_muxer(const char* srcfilename)
{
	std::auto_ptr<Muxer> muxer(new Muxer);
	muxer->Create(generatedstfilename(srcfilename), MEDIAMUXER_CONTAINER_FORMAT_MP4);
	m_muxer_video_track_index = muxer->AddTrack(m_codec[VIDEO_ENCODER]->GetMediaFormat());
	m_muxer_audio_track_index = muxer->AddTrack(m_codec[AUDIO_ENCODER]->GetMediaFormat());
	m_muxer = muxer.release();
}
```

>> ```{.c++}
void TranscodingEngine::create_resizer(int target_width, int target_height)
{
	std::auto_ptr<ImageResizer> resizer(new ImageResizer);
	resizer->Create(target_width, target_height);
	m_resizer = resizer.release();
}
```
>* After the essential objects have been created and prepared the demuxer and the muxer are started for transcoding. Once all of the packets have been processed, the muxer and the demuxer are stopped and transcoding is finished.

> ```{.c++}
void TranscodingEngine::Transcoding(const char* srcfilename, unsigned int duration, const CodecInfo& venc, const CodecInfo& aenc)
{
	device_power_request_lock(POWER_LOCK_CPU, 0);
	prepare(srcfilename, duration, venc, aenc);
	m_demuxer->Start();
	m_muxer->Start();
	transcoding();
	m_muxer->Stop();
	m_demuxer->Stop();
	unprepare();
	device_power_release_lock(POWER_LOCK_CPU);
}
```
  
>>* The transcoder function considers PTS (presentation time stamp) for packets from each track. If this is not considered, the transcoder may slow down or even hang as packets may overflow within the demuxer. The transcoder function runs sleep for each iteration so that the demuxer, muxer, and the codec could run smoothly.


>> ```{.c++}
void TranscodingEngine::transcoding()
{
	int video_counter[MAX_COUNTER] = {0,}; //to represent the progress
	int audio_counter[MAX_COUNTER] = {0,};
	int iteration = 0;
	unsigned int video_pts = 0, audio_pts = 0;
	m_bcanceled = false;
	while(!m_bcanceled)
	{		
		process_track(m_demuxer->GetVideoTrackIndex(), m_muxer_video_track_index, m_codec[VIDEO_DECODER], m_codec[VIDEO_ENCODER], video_counter, video_pts);
		do
		{
			process_track(m_demuxer->GetAudioTrackIndex(), m_muxer_audio_track_index, m_codec[AUDIO_DECODER], m_codec[AUDIO_ENCODER], audio_counter, audio_pts);
		}while(audio_pts <= video_pts && m_codec[AUDIO_ENCODER]->IsEoS()==false);
		if(m_codec[VIDEO_ENCODER]->IsEoS() == true && m_codec[AUDIO_ENCODER]->IsEoS() == true)
		{
			break;
		}
		m_progress_count = video_counter[ENCODE_COUNTER];
		usleep(500000);
	}
	m_muxer->CloseTrack(m_muxer_video_track_index);
	m_muxer->CloseTrack(m_muxer_audio_track_index);
	usleep(1000000);
}
```

>>* Each track is handled as explained below.

>>>* `feed_decoder_with_packet`: Encoded packets are taken from the demuxer and inserted to the input queue of the decoder.

>>> ```{.c++}
bool TranscodingEngine::feed_decoder_with_packet(CodecBase* decoder, int track_index, int& count, unsigned int& pts)
{
	media_packet_h demux_packet = NULL;
	if(m_demuxer->IsEoS(track_index) == true)
		return true;
	if(m_demuxer->ReadSeample(track_index, &demux_packet))
	{
		++count;
		pts = get_pts_in_msec(demux_packet);
		dlog_print(DLOG_DEBUG, "TranscodingEngine", "%dth demuxed packet [pts:%u]", count, pts);
		if(!decoder->InsertPacket(demux_packet))
		{
			dlog_print(DLOG_ERROR, "TranscodingEngine", "while putting the %d th packet to the decoder", count);
			return false;
		}
	}
	return true;
}
```

>>>* `feed_encoder_with_packet`: The decoded packets from the decoder are taken and inserted to the input queue of the encoder. If necessary, images are resized by using image transform. 


>>> ```{.c++}
bool TranscodingEngine::feed_encoder_with_packet(CodecBase* decoder, CodecBase* encoder, int& count)
{
	media_packet_h decoded_packet = NULL;
	if(decoder->IsEoS()==true)
		return true;
	if(decoder->GetPacket(decoded_packet))
	{
		++count;
		dlog_print(DLOG_DEBUG, "TranscodingEngine", "%dth decoded packet", count);
		if(m_resizer) //there will be no resizer object if the resolutions of a source and a target video are identical
		{
			if(resize_resolution_if_image(&decoded_packet)==false)
			{
				dlog_print(DLOG_ERROR, "TranscodingEngine", "while resizing the %d th packet", count);
				return false;
			}
		}
		if(encoder->InsertPacket(decoded_packet)==false)
		{
			dlog_print(DLOG_ERROR, "TranscodingEngine", "while putting the %d th packet to the encoder", count);
			return false;
		}
	}
	return true;
}
```

>>>* `feed_muxer_with_packet`: The output packets is taken from the encoder and sent to the muxer to produce output. 


>>> ```{.c++}
bool TranscodingEngine::feed_muxer_with_packet(CodecBase* encoder, int muxer_track_index, int& count)
{
	bool bret = true;
	if(encoder == NULL)
		return false;
	media_packet_h encoded_packet;
	if(encoder->IsEoS()==false)
	{
		if(encoder->GetPacket(encoded_packet))
		{
			++count;
			bret = m_muxer->WriteSample(muxer_track_index, encoded_packet);
			media_packet_destroy(encoded_packet);
			dlog_print(DLOG_DEBUG, "TranscodingEngine", "%dth encoded packet", count);
		}
	}
	return bret;
}
```

>>* If any error occurs in the module above, process_track throws an exception and halts transcoding.


>> ```{.c++}
void TranscodingEngine::process_track(int track_index, int muxer_track_index, CodecBase* decoder, CodecBase* encoder, int counter[], unsigned int& pts)
{
	if(encoder->IsEoS()==true)
		return;
	if(feed_decoder_with_packet(decoder, track_index, counter[DEMUX_COUNTER], pts)==false)
	{
		throw std::runtime_error("fail to feed_decoder_with_packet");
	}
	if(feed_encoder_with_packet(decoder, encoder, counter[DECODE_COUNTER])==false)
	{
		throw std::runtime_error("fail to feed_encoder_with_packet");
	}
	if(feed_muxer_with_packet(encoder, muxer_track_index, counter[ENCODE_COUNTER])==false)
	{
		throw std::runtime_error("fail to feed_muxer_with_packet");
	}
}
```
