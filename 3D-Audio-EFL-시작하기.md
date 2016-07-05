# **3D Audio EFL 시작하기**

글쓴이: 이승빈(mercileesb@sogang.ac.kr)  
이 문서는 [타이젠 공식 페이지](https://developer.tizen.org/) 내용을 바탕으로 만들어졌습니다.


***

## EFL (Enlightenment Foundation Libraries)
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

## 소스 코드  

### 관련 헤더파일  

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

### AudioRoom  
> Listener와 Source 객체가 나타날 Room 객체이다.

```c++
void AudioRoom::Create(Evas_Object* box)
{
	m_eventrect = evas_object_rectangle_add(evas_object_evas_get(box));
	if(m_eventrect == NULL)
	{
		throw std::runtime_error("fail to create an audio room");
	}
	evas_object_size_hint_weight_set(m_eventrect, EVAS_HINT_EXPAND, EVAS_HINT_EXPAND);
	evas_object_size_hint_align_set(m_eventrect, EVAS_HINT_FILL, EVAS_HINT_FILL);
	evas_object_color_set(m_eventrect, 255, 255, 255, 255);
	evas_object_repeat_events_set(m_eventrect, EINA_TRUE);
	elm_box_pack_end(box, m_eventrect);
	evas_object_show(m_eventrect);

	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_DOWN, mousedown_cb, this);
	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_MOVE, mousemove_cb, this);
	evas_object_event_callback_add(box, EVAS_CALLBACK_MOUSE_UP, mouseup_cb, this);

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
| evas_object_show() | Evas 객체를 화면에 띄운다 |
| evas_object_event_callback_add() | Evas 객체에서 발생하는 이벤트 콜백 함수를 등록한다 |
| Create() | 선택된 소스 객체들을 생성한다 |




***

### 3D Audio Manager 어플리케이션 기본 화면
![](https://cloud.githubusercontent.com/assets/11785361/16574871/6ede12e4-42be-11e6-8108-606364e2fc1d.PNG)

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

### 소스 선택 화면

> 소스는 최대 5개까지 선택 가능하다. 

![](https://cloud.githubusercontent.com/assets/11785361/16577518/bacc17fc-42d0-11e6-8677-c86d90ae33dc.png)  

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

### 소스 선택 후  

> 소스를 선택하면 버튼이 추가된다.  
추가된 버튼을 눌러주면 Room 안에 들어가게 된다. :arrow_right:  ```void ObjectinRoom::Show()```  
다시 버튼을 눌러주면 Room 안에서 나오게 된다. :arrow_right: ```void ObjectinRoom::Hide()```  

![](https://cloud.githubusercontent.com/assets/11785361/16577516/ba883992-42d0-11e6-8d81-916f1e91ec2d.png)  
 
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

### Listener & Source 객체 이동  

> Listener와 Source 객체를 Room 안 에서 자유자재로 움직여 OpenAL 적용을 확인해 볼 수 있다.  

![](https://cloud.githubusercontent.com/assets/11785361/16577517/bab688d8-42d0-11e6-91c5-369a8acdf442.png)  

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
| ResetSource() | 소스를 초기화한다 |
| PushSource() | Room을 초기화한다 |
***

