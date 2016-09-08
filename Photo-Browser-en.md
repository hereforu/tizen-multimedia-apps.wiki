# <img src="https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png" width="50%">

##Making A Multimedia Native App - 1. PhotoBrowser**


1. [PhotoBrowser Application Overview](#brief)
1. [Views](#views)
1. [Manipulating libExif](#exif)

## <a name="brief"></a> PhotoBrowser Application Overview

PhotoBrowser Application parses the EXIF data of JPEG image files on the device. If no EXIF data is stored in the image, EXIF data block is inserted. It also provides slide show feature.
PhotoBrowser Application demonstrates how LibExif is manipulated in the native Tizen environment.

## <a name="views"></a> Views

* ImageListView: Image file selection view

> [ImageListView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/imagelistview.h)
> [ImageListView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/imagelistview.cpp)

* InfoView: EXIF data is displayed for the selected image.

> [InfoView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/infoview.h)
> [InfoView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/infoview.cpp)


* ImageView: Slide Show View

> [ImageView.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/imageview.h)
> [ImageView.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/imageview.cpp)


After selecting an image in ImageListView, EXIF data is searched for. If found, the screen displays InfoView, otherwise, the user is asked whether to add EXIF data to the image. If the user presses OK, the screen displays InfoView and the newly created EXIF data is shown.

![photo_views](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/exif_views.png)

## <a name="exif"></a> [libExif Application](http://libexif.sourceforge.net/)

* EXIF meta-data shows info such as camera manufacturer, model, orientation, date and time, ISO, and GPS coordinates. Additionally, it has room for MakerNote, in which the device manufacturer can store notes. 


* LibExif is an open-source library that allows writing and reading EXIF data for images. The Tizen Platform uses libExif, which many developers find familiar to exploit.
* Primary Data Structures

> <img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/exif_primary_ds.png" width="50%">

>
| Item | Description |
| ---- | ----------- |
| ExifLoader | File state after loaded as file or from memory |
| ExifData | EXIF data stored in image file |
| ExifContent | EXIF tag stored in a single IFD |
| ExifEntry | Data entry for a single tag |
| ExifMnoteData | Data stored for the MakerNote tag |
| ExifLog | Log state |


* Implementing EXIF Class

> This is a class that reads the EXIF data from image and parses the data to provide information in struct.
> [exif.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/exif.h)
> [exif.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/exif.cpp)

>* In order to use libExif `<libexif/exif-data.h>` has to be included.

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

>* `EXIF::Open` extracts tags and tagged data from images with EXIF data and constructs `ExifTag_Value` vector.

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
 
>>* `exif_data_new_from_file` fetches ExifData struct from image files. The ExifData object is used to fetch ExifContent struct, so it is taken as a member variable. If ExifData is not created, it is implied that the specified image does not contain EXIF data.

>>* `build_contents_entries` is a function that fetches ExifContent from ExifData and constructs ExifEntry. ExifTagCollection is used for managing them because ExifContent and ExifEntry are in a hierarchical relationship.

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

>>* `exif_data_foreach_content` is a registered callback function used for relaying 'ExifContent, which triggers call to 'exif_content_foreach_entry' to extract `ExifEntry` from `ExifContent`.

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



* Implementing EXIFCreator Class
> A Class that adds EXIF data Exif Data to image files

> [exifcreator.h](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/inc/exifcreator.h)
> [exifcreator.cpp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/photobrowser/src/exifcreator.cpp)

>* It is possible to create tags for each item, but only Resolution and Comment tags have been implemented in the sample application. 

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

>* `create_exifdata` creates an empty `ExifData`.
  
> ```{.c++}
bool EXIFCreator::Create(const char* jpegfilename)
{
	if((m_data = create_exifdata())==NULL)
		return false;
	m_jpegfilename = jpegfilename;
	return true;
}
```

>>* `create_exifdata` creates `ExifData` by using many of the functions provided by libExif and makes specifications for a few options. In the sample application, the JPEG image compression is set to 'comply' and EXIF block byte order to little endian.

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

>* When adding a value that corresponds to a tag in `ExifData`, the tag first has to be created and value assigned to it. The function `AddResolution` creates tags for ImageWidth, ImageLength and writes the proper values for each.


> ```{.c++}
void EXIFCreator::AddResolution(int width, int height)
{
	ExifEntry* width_entry = get_or_create_tag_ifnone(m_data, EXIF_IFD_0, EXIF_TAG_IMAGE_WIDTH);
	setdata(width_entry->data, width_entry->format, width);
	ExifEntry* length_entry = get_or_create_tag_ifnone(m_data, EXIF_IFD_0, EXIF_TAG_IMAGE_LENGTH);
	setdata(length_entry->data, length_entry->format, height);
}
```

>>* `get_or_create_tag_ifnone` fetches a specific tag from `ExifData` or adds a specified tag to image.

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

>>* Different functions such as `exif_set_short`, `exif_set_long`, `exif_set_sshort`, or `exif_set_slong` are used to specify values depending on the type of the tag in question.

>* When inserting ASCII string such as adding comment, then memory has to be allocated for `entry->data`. The function `get_or_create_tag_with_memory_ifnone` can be called if the tag under consideration requires memory. To specify value, the string array can be copied directly in memory to entry->data. 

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

>* `WriteExif` constructs exif block and merges the two data blocks in the image.

  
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

>>* `readjpegfile` opens the specified JPEG file and reads from Start of Image(SOI). The content is stored in`jpeg_data` and passed to the caller of the function.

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

>>* `getexifblock` constructs data chunk, which can be readily added to the JPEG file via `exif_data_save_data` function of libExif.

>> ```{.c++}
void EXIFCreator::getexifblock(unsigned char** exif_data, unsigned int* length)
{
	exif_data_save_data(m_data, exif_data, length);
	if(exif_data == NULL)
		throw std::runtime_error("fail to exif_data_save_data");
}
```

>>* exif heaer, exif data length, exif data, and the JPEG data from the source file are written in sequence in order to write as the resultant file.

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


