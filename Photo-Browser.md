# <img src="https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png" width="50%">

##Multimedia Native App 만들기 - 1. PhotoBrowser**

1. [PhotoBrowser Application 개요](#brief)
1. [화면 구성](#views)
1. [libExif 활용](#exif)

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
	ExifData* m_data;
        std::vector<ExifTag_Value> m_supported_tag_and_values;	
	std::vector<ExifTagCollection> m_contents;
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

>>* `exif_data_foreach_content` 함수는 등록된 callback 함수로 `ExifContent`를 전달해준다. 연쇄적으로 `exif_content_foreach_entry`함수를 통해서 `ExifContent`로부터 `ExifEntry`를 추출한다.

>> ```{.c++}
void EXIF::build_contents_entries()
{
	exif_data_foreach_content(m_data, foreach_content_cb, (void*)this);
}
void EXIF::foreach_content(ExifContent* content)
{
	m_contents.push_back(ExifTagCollection(content));
	exif_content_foreach_entry(content, foreach_entry_cb, (void*)this);
}
void EXIF::foreach_entry(ExifEntry* entry)
{
	m_contents.back().entries.push_back(entry);
}
void EXIF::foreach_content_cb(ExifContent* content, void* data)
{
	EXIF* exif = (EXIF*)data;
	exif->foreach_content(content);
}
void EXIF::foreach_entry_cb(ExifEntry* entry, void* data)
{
	EXIF* exif = (EXIF*)data;
	exif->foreach_entry(entry);
}
```



* EXIFCreator Class 구현
> Exif Data를 만들어 사진 파일에 삽입하는 Class

> [exifcreator.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/exifcreator.h)
> [exifcreator.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/exifcreator.cpp)

>* 모든 항목에 대해서 tag를 만들 수 있으나, Sample App에서는 Resolution과 Comment만 구현되어 있다. 

> ```{.c++}
#include <libexif/exif-data.h>
class EXIFCreator
{
public:
	EXIFCreator();
	~EXIFCreator();
	bool Create(const char* jpegfilename);
	void AddResolution(int width, int height);
	void AddComment(const char* text);
	void WriteExif();
        ...
private:
        ExifData* m_data;
};
```

>* `create_exifdata`를 통해 비어 있는 `ExifData`를 생성한다.
  
> ```{.c++}
bool EXIFCreator::Create(const char* jpegfilename)
{
	if((m_data = create_exifdata())==NULL)
		return false;
	m_jpegfilename = jpegfilename;
	return true;
}
```

>>* `create_exifdata`는 libExif 에서 제공하는 함수들을 사용하여 `ExifData`를 생성하고, 몇 가지 option들을 설정한다. 여기에서는 JPEG 압축 이미지 Spec을 준수하고 EXIF Block의 Byte order는 Little Endian으로 설정하였다.

>> ```{.c++}
ExifData* EXIFCreator::create_exifdata()
{
	ExifData *data = exif_data_new();
	if(data == NULL)
	{
		dlog_print(DLOG_DEBUG, "EXIFCreator", "fail to exif_data_new");
		return NULL;
	}
	exif_data_set_option(data, EXIF_DATA_OPTION_FOLLOW_SPECIFICATION);
	exif_data_set_data_type(data, EXIF_DATA_TYPE_COMPRESSED);
	exif_data_set_byte_order(data, EXIF_BYTE_ORDER_INTEL); 
	exif_data_fix(data);
	return data;
}
```

>* 생성된 `ExifData`에 특정 Tag에 대한 값을 삽입하기 위해서는 Tag를 생성하고, 생성된 Tag에 값을 할당해야 한다. `AddResolution`함수는 ImageWidth, ImageLength Tag를 생성하고 실제 사진의 resolution을 설정하는 함수이다.

> ```{.c++}
void EXIFCreator::AddResolution(int width, int height)
{
	ExifEntry* width_entry = get_or_create_tag_ifnone(m_data, EXIF_IFD_0, EXIF_TAG_IMAGE_WIDTH);
	setdata(width_entry->data, width_entry->format, width);
	ExifEntry* length_entry = get_or_create_tag_ifnone(m_data, EXIF_IFD_0, EXIF_TAG_IMAGE_LENGTH);
	setdata(length_entry->data, length_entry->format, height);
}
```

>>* `get_or_create_tag_ifnone`은 생성된 `ExifData`에서 특정 tag를 가져오거나 삽입하는 기능을 수행한다

>> ```{.c++}
ExifEntry* EXIFCreator::get_or_create_tag_ifnone(ExifData* data, ExifIfd ifd, ExifTag tag)
{
	ExifEntry *entry = exif_content_get_entry(data->ifd[ifd], tag);
	if(entry == NULL) //create one if there is no given tag
	{
		entry = exif_entry_new ();
		entry->tag = tag;
		exif_content_add_entry (data->ifd[ifd], entry);
		exif_entry_initialize (entry, tag);
		exif_entry_unref(entry);
	}
	return entry;
}
```

>>* Tag의 Type에 따라 `exif_set_short`, `exif_set_long`, `exif_set_sshort`, `exif_set_slong` 함수를 사용하여 값을 설정할 수 있다.

>* Comment와 같이 ASCII string 을 삽입해야 하는 경우엔 `entry->data`를 위한 메모리를 할당해 주어야 한다. `get_or_create_tag_with_memory_ifnone`는 메모리를 할당해야 하는 Tag를 생성해야할 경우 참고할 수 있다. 값 설정은 entry->data에 설정하고자 하는 값 배열을 직접 메모리 복사 해주면 된다. 

> ```{.c++}
void EXIFCreator::AddComment(const char* text)
{
	int len = strlen(text);
	char* mem = new char[8+len];
	memcpy(mem, "ASCII\0\0\0", 8);
	memcpy(mem+8, text, len);
	ExifEntry* comment_entry = get_or_create_tag_with_memory_ifnone(m_data, EXIF_IFD_EXIF, EXIF_TAG_USER_COMMENT, 8+len);
	memcpy(comment_entry->data, mem, 8+len);
	delete[] mem;
}
ExifEntry* EXIFCreator::get_or_create_tag_with_memory_ifnone(ExifData* data, ExifIfd ifd, ExifTag tag, unsigned buflength)
{
	ExifEntry *entry = exif_content_get_entry(data->ifd[ifd], tag);
	if(entry == NULL) //create one
	{
		ExifMem *mem = exif_mem_new_default();
		entry = exif_entry_new_mem(mem);
		entry->data = (unsigned char*)exif_mem_alloc(mem, buflength);
		entry->size = (size_t)buflength;
		entry->tag = tag;
		entry->components = (size_t)buflength;
		entry->format = EXIF_FORMAT_UNDEFINED;
		exif_content_add_entry (data->ifd[ifd], entry);
		exif_mem_unref(mem);
		exif_entry_unref(entry);
	}
	return entry;
}
```

>* `WriteExif`는 exif block을 구성한 후, 원본 사진의 Image 부분 앞에 두 data를 결합하는 과정으로 진행된다.
  
> ```{.c++}
bool EXIFCreator::WriteExif()
{
	...
	try
	{
		readjpegfile(m_jpegfilename.c_str(), &image_data, &image_data_len);
		getexifblock(&exif_data, &exif_data_len);
		writejpegfile_with_exif(m_jpegfilename.c_str(), exif_data, exif_data_len, image_data, image_data_len);
	}
	catch(const std::runtime_error& e)
	{
		dlog_print(DLOG_ERROR, "EXIF", e.what());
	        ...
	}
```

>>* `readjpegfile`은 JPEG 파일을 열어서 Start of Image(SOI) 부분부터 읽어 들여 `jpeg_data`에 저장하여 넘겨준다.

>> ```{.c++}
void EXIFCreator::readjpegfile(const char* jpegfilename, unsigned char** jpeg_data, unsigned int* length)
{
	const int image_start_offset = 20; //from SOI (FF D8)!! offset is 20 generally
	*jpeg_data = NULL;
	FILE* fp = fopen(jpegfilename, "rb");
	if(fp == NULL)
	{
		throw std::runtime_error("fail to open a file for reading");
	}
	int file_length = get_file_length(fp);
	*length = read_data_from_to(fp, image_start_offset, file_length-1, jpeg_data);
	fclose(fp);
	if(*length == 0)
	{
		throw std::runtime_error("fail to readjpegfile");
	}
}
```

>>* `getexifblock`은 libExif의 `exif_data_save_data` 함수를 통해서 jpeg 파일에 write할 수 있는 형태의 data chunk를 구성한다.

>> ```{.c++}
void EXIFCreator::getexifblock(unsigned char** exif_data, unsigned int* length)
{
	exif_data_save_data(m_data, exif_data, length);
	if(exif_data == NULL)
		throw std::runtime_error("fail to exif_data_save_data");
}
```

>>* exif heaer, exif data length, exif data, 그리고 원본 파일에서 읽어 놓은 jpeg data를 순서대로 write하여 결과 파일을 만들어낸다.

>> ```{.c++}
void EXIFCreator::writejpegfile_with_exif(const char* dstjpegfilename, const unsigned char* exif_data, int exif_data_length, const unsigned char* image_data, int image_data_length)
{
	const char exif_header[] = { //exif
	  0xff, 0xd8, 0xff, 0xe1
	}; 
	std::ofstream fout;
	try
	{
		fout.open(dstjpegfilename, std::ios::binary);
		fout.write(exif_header, sizeof(exif_header));
		//big-endian according to exif spec
		fout.put((exif_data_length+2) >> 8);
		fout.put((exif_data_length+2) & 0xff);
		fout.write((const char*)exif_data, exif_data_length);
		fout.write((const char*)image_data, image_data_length);
		fout.close();
	}
	catch(std::exception& e)
	{
		if(fout.is_open())
			fout.close();
		throw std::runtime_error("fail to writejpegfile_with_exif");
	}
}
```


