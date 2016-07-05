# **타이젠 EFL 시작하기**
https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__EFL__Group.html
글쓴이: 이승빈(mercileesb@sogang.ac.kr)  
이 문서는 [타이젠 공식 페이지](https://developer.tizen.org/) 내용을 바탕으로 만들어졌습니다.

참고문헌 : https://developer.tizen.org/sites/default/files/documentation/guide_to_developing_tizen_native_application_ko_1.pdf
***

## EFL (Enlightenment Foundation Libraries)
타이젠 네이티브 API는 EFL을 메인으로 구성되어 있으며, EFL은 여러 가지 라이브러리가 합쳐진 모음이다.
![](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.tutorials/html/images/efl_libraries.png)

상위 라이브러리는 하위 라이브러리를 참조한다. 예를 들어서, Elementary는 하위의 모든 라이브러리들에 의존하고 있으며
Ecore같은 경우 Evas, Eet, Eina를 참조한다

* Eina : EFL의 가장 기본이 되는 자료구조 라이브러리
* Edje : 복잡한 GUI 구성을 위한 기능 제공, 
* Ecore : 사용자 편의를 위해 제공되는 시스템 기반 라이브러리(메인루프, 타이밍, 이벤트, 커넥션, IPC, 쓰레드 등)
* Evas : 캔버스의 역할 담당, 윈도우 내에 이미지, 사각형, 선, 텍스트 등을 표현, 모든 출력물은 객체화
* Elementary : 위젯 툴킷 라이브러리, 버튼, 리스트, 레이블 등 제공

***  

## audioroom

### 클래스 생성 후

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
| evas_object_rectangle_add() | Evas 객체 box에 rectagle 객체를 생성한다 |
| evas_object_size_hint_weight_set() | Evas 객체의 크기 가중치를 설정한다 |
| evas_object_size_hint_aligh_set() | Evas 객체의 정렬을 설정한다 |
| evas_object_color_set() | Evas 객체의 색상을 설정한다 |
| evas_object_repeat_events_set() | Evas 오브젝트의 반복 상태를 설정한다 |
| elm_box_pack_end() | m_eventrect 객체를 box 객체에 추가한다 |
| evas_object_show() | Evas 객체를 화면에 띄운다 |
| evas_object_event_callback_add() | Evas 객체에서 발생하는 이벤트 콜백 함수를 등록한다 |




***

## mainveiw

### 클래스 처음 생성 후 초기값 설정
```c++
MainView::MainView()
	:m_room(NULL), m_pack(NULL)
{

	m_srcbtnindexmap[0].cbfunc = MainView::clicked_source0_cb;
	m_srcbtnindexmap[0].index = -1;
	m_srcbtnindexmap[1].cbfunc = MainView::clicked_source1_cb;
	m_srcbtnindexmap[1].index = -1;
	m_srcbtnindexmap[2].cbfunc = MainView::clicked_source2_cb;
	m_srcbtnindexmap[2].index = -1;
	m_srcbtnindexmap[3].cbfunc = MainView::clicked_source3_cb;
	m_srcbtnindexmap[3].index = -1;
	m_srcbtnindexmap[4].cbfunc = MainView::clicked_source4_cb;
	m_srcbtnindexmap[4].index = -1;
}
```

## 3D Audio Manager 어플리케이션 기본 화면
![](https://cloud.githubusercontent.com/assets/11785361/16574871/6ede12e4-42be-11e6-8108-606364e2fc1d.PNG)

Room 객체 위에 좌표를 갖는 Listener 객체가 있다.  
그리고 하단에 버튼이 존재한다.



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

