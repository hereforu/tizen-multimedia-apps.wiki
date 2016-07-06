# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 2. Photo Browser**

1. [개발 환경 구축](#systems)
1. [Photo Browser 기능 설계](#function)
1. [미디어 컨텐츠 API 시작하기](#mediacontent)
1. [Exif 이란?](#exif)
1. [Photo Browser Model 구현](#model)
1. [Photo Browser EFL](#EFL)
1. [빌드 및 실행](#build)

## <a name="systems"></a> 개발 환경 구축  

## <a name="function"></a> Photo Browser 기능 설계

***

### EXIF 기반 Photo Browser

#### 사진 선택 및 재생

| 항목 | 사진 선택 및 재생 |
| ---- | ---------------- |
| Pre Condition | App이 실행되어 사진이 나열되어 있는 상태 |
| Main Scenario | 1. 사용자는 사진 선택 option을 선택하거나 특정 사진을 2초 이상 touch 하여 사진 선택 모드로 진입한다.</br> 2. App은 모든 사진의 오른쪽 상단에 check box를 표시한다.</br> 3. 사용자는 check box를 touch 하여 1개 이상의 사진을 선택하거나 선택 해제할 수 있다.</br> 4. 사용자는 선택 모드 option 을 해제하거나 return key를 눌러 선택 모드를 빠져나온다. |
| Alternative<br>Scenario | A.1	사진 선택 모드가 아니고 특정 사진을 2초 이상 touch 하지 않는 경우, tap한 사진부터 정렬된 순서대로 재생을 시작한다.<br>&nbsp;&nbsp;&nbsp; A.1.1 재생이 끝나거나 return key 를 누르면 브라우징 화면으로 복귀한다.<br>A.3 Context menu 를 띄어 선택 재생을 시작할 수 있다.<br>&nbsp;&nbsp;&nbsp;A.3.1 재생이 끝나거나 return key 를 누르면 브라우징 화면으로 복귀한다. |
| Exception<br>Scenario | 특정 사진의 재생에 실패하는 경우 해당 사진은 건너 뛰고 다음 사진 재생으로 넘어간다. |
| Post Condition | 사진의 오른쪽 상단에 check box가 표시되어 사진이 선택되고 해제됨을 알 수 있다. |
| Constraints | N/A |
| 평가 방법 | Check box를 통해서 사진을 선택해보고 선택한 사진이 모두 재생되는지 확인한다. |

## <a name="mediacontent"></a> 미디어 컨텐츠 API 시작하기
## <a name="exif"></a> Exif 란?

* 자세한 내용은 [LibExif Library References](http://libexif.sourceforge.net/) 를 참고한다.

#### 1.JPEG 파일의 Exif 정보 조작에 대한 메소드와 인터페이스를 제공한다. 파일이 변경되더라도 메타데이터를 보존한다.
#### 2.EXIF의 메타데이터 : 카메라 제조사, 카메라 모델, 회전 방향, 날짜와 시간 정보, ISO, GPS 정보 등
#### 3. 주요기능 :
2. Loading the Exif data : JPEG 파일로부터 Exif 정보 검색, 썸네일 이미지 검색<br>
2. Adding Exif data : Exif 정보 저장<br>
2. Updating the Exif data : Exif 정보 수정 및 저장<br>
2. Copying the Exif data : 다른 JPEG 파일로 Exif 정보 복사



| Interfaces | Description |
| ---------- | ----------- |
| _ExifManagerObject_ | Tizen 플랫폼 위에서 나타나는 인터페이스.<br>exif객체를 이용하여 JPEG파일에 있는 Exif data 접근 가능|
| _ExifManager_ | _ExifInformation_ 객체를 검색하고, Exif data를 JPEG 파일에 저장<br>* ```getExifInfo``` : _ExifInformation_ 객체를 가져와서 수정 가능<br>* ```saveExifInfo``` : Exif data를 저장<br>* ```getThumbnail``` : JPEG파일의 Thumbnail을 가져옴 |
| _ExifInit_ | _ExifInformation_ 속성에 대한 상세한 정보가 담긴 Dictionary |
| _ExifInformation_ | Exif tag에 대한 정보 |
| _ExifInformationSuccessCallback_ | _ExifInformation_에 대한 접근이 성공했음을 알림<br>```Exif.getExifInfo()```에서 사용 |
| _ExifThumbnailSuccessCallback_ | _ExifThumbnail_에 대한 접근이 성공했음을 알림<br>```Exif.getThumbnail()```에서 사용 |


#### Primary Data Structures
| 항목 | Description |
| ---- | ----------- |
| ExifLoader | file이나 memory 에서 불러진 파일의 상태 |
| ExifData | 이미지 파일에 담긴 Exif data |
| ExifContent | 하나의 IFD에 담긴 모든 Exif 태그 |
| ExifEntry | 하나의 태그에 담긴 데이터 |
| ExifMnoteData | MakerNote 태그에 있는 모든 data |
| ExifLog | Log 상태 정보 |


## <a name="model"></a> Photo Browser Model 구현
## <a name="EFL"></a> Photo Browser EFL




## <a name="build"></a> 빌드 및 실행

> [tizen-multimedia-apps/phtobrowser](https://github.com/hereforu/tizen-multimedia-apps/tree/master/photobrowser)

1. git을 이용하여 tizen-multimedia-apps/phtobrowser 다운로드  
1. tizen sdk에서 tizen project 생성  
1. 다운로드한 폴더를 import  
 :exclamation: ```.project``` 파일이 없어서 import가 되지 않는다면 기본 템플릿을 생성 후 소스코드 추가  
1. App 실행  

