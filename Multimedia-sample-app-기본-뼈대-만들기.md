1. [Tizen Native Application Project **Basic UI** template](https://github.com/hereforu/tizen-multimedia-apps/wiki/Multimedia-sample-app-기본-뼈대-만들기#basic_ui)
1. [Model-View 구조 생성](https://github.com/hereforu/tizen-multimedia-apps/wiki/Multimedia-sample-app-기본-뼈대-만들기#skeleton)

## <a name="basic_ui"></a>Tizen Native Application Project **Basic UI** template
<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/basic_ui.png" width="500">



Tizen Native Application을 만들기 위해 Tizen IDE에서 Basic UI Template을 선택하면 아래와 같은 기본 코드가 생성된다.

```{.c++}
typedef struct appdata {
	Evas_Object *win;
	Evas_Object *conform;
	Evas_Object *label;
} appdata_s;
```
System Event 처리 부분
```{.c++}
static bool
app_create(void *data)
{
	/* Hook to take necessary actions before main event loop starts
		Initialize UI resources and application's data
		If this function returns true, the main loop of application starts
		If this function returns false, the application is terminated */
	appdata_s *ad = data;

	create_base_gui(ad);

	return true;
}

static void
app_control(app_control_h app_control, void *data)
{
	/* Handle the launch request. */
}

...
```
Window 생성 부분
```{.c++}
static void
create_base_gui(appdata_s *ad)
{
	/* Window */
	/* Create and initialize elm_win.
	   elm_win is mandatory to manipulate window. */
	ad->win = elm_win_util_standard_add(PACKAGE, PACKAGE);
	elm_win_autodel_set(ad->win, EINA_TRUE);

	if (elm_win_wm_rotation_supported_get(ad->win)) {
		int rots[4] = { 0, 90, 180, 270 };
		elm_win_wm_rotation_available_rotations_set(ad->win, (const int *)(&rots), 4);
	}

	evas_object_smart_callback_add(ad->win, "delete,request", win_delete_request_cb, NULL);
	eext_object_event_callback_add(ad->win, EEXT_CALLBACK_BACK, win_back_cb, ad);

	/* Conformant */
	/* Create and initialize elm_conformant.
	   elm_conformant is mandatory for base gui to have proper size
	   when indicator or virtual keypad is visible. */
	ad->conform = elm_conformant_add(ad->win);
	elm_win_indicator_mode_set(ad->win, ELM_WIN_INDICATOR_SHOW);
	elm_win_indicator_opacity_set(ad->win, ELM_WIN_INDICATOR_OPAQUE);
	evas_object_size_hint_weight_set(ad->conform, EVAS_HINT_EXPAND, EVAS_HINT_EXPAND);
	elm_win_resize_object_add(ad->win, ad->conform);
	evas_object_show(ad->conform);

	/* Label */
	/* Create an actual view of the base gui.
	   Modify this part to change the view. */
	ad->label = elm_label_add(ad->conform);
	elm_object_text_set(ad->label, "<align=center>Hello Tizen</align>");
	evas_object_size_hint_weight_set(ad->label, EVAS_HINT_EXPAND, EVAS_HINT_EXPAND);
	elm_object_content_set(ad->conform, ad->label);

	/* Show window after base gui is set up */
	evas_object_show(ad->win);
}
```

System event handler 등록
```{.c++}
int main(int argc, char *argv[])
{
	appdata_s ad = {0,};
	int ret = 0;

	ui_app_lifecycle_callback_s event_callback = {0,};
	app_event_handler_h handlers[5] = {NULL, };

	event_callback.create = app_create;
	event_callback.terminate = app_terminate;
	event_callback.pause = app_pause;
	event_callback.resume = app_resume;
	event_callback.app_control = app_control;

	ui_app_add_event_handler(&handlers[APP_EVENT_LOW_BATTERY], APP_EVENT_LOW_BATTERY, ui_app_low_battery, &ad);
	ui_app_add_event_handler(&handlers[APP_EVENT_LOW_MEMORY], APP_EVENT_LOW_MEMORY, ui_app_low_memory, &ad);
	ui_app_add_event_handler(&handlers[APP_EVENT_DEVICE_ORIENTATION_CHANGED], APP_EVENT_DEVICE_ORIENTATION_CHANGED, ui_app_orient_changed, &ad);
	ui_app_add_event_handler(&handlers[APP_EVENT_LANGUAGE_CHANGED], APP_EVENT_LANGUAGE_CHANGED, ui_app_lang_changed, &ad);
	ui_app_add_event_handler(&handlers[APP_EVENT_REGION_FORMAT_CHANGED], APP_EVENT_REGION_FORMAT_CHANGED, ui_app_region_changed, &ad);

	ret = ui_app_main(argc, argv, &event_callback, &ad);
	if (ret != APP_ERROR_NONE) {
		dlog_print(DLOG_ERROR, LOG_TAG, "app_main() is failed. err = %d", ret);
	}

	return ret;
}
```
기본 생성 코드는 application이 처리해야 할 system event를 처리하는 부분과 window와 label을 생성하는 부분으로 구성되어 있다.
여기에 더해 3개의 sample app들을 개발하는데 있어 공통된 부분을 묶어 공통 Code를 먼저 작성해본다. 

공통 Code는 아래 조건들을 고려하여 설계하였다.
* 기본 생성 코드 변경 최소화
* 개발 편의성을 위해 C++ 언어 사용
* 각 App은 복수개의 View(Page)를 가지며, 일관된 방식으로 Navigation 진행  

## <a name="skeleton"></a>Model-View 구조 생성
<p align="center">
<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/app_basic_structure2.png" width="400">
</p>
위 그림과 같이 공통 Code는 간단한 구조를 가지고 있다. 각 Page의 화면 구성을 [View](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/view.h)에서 담당하고 View에서 보여주는 Data는 [Model](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/model.h)을 통해서 관리하고 접근할 수 있도록 한다. [Frame](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/frame.h)은 전체 Window와 View간 navigation을 담당하고, 전체 객체에 대한 관리와 System Event 처리는 [MultimediaApp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/multimediaapp.h)이 담당한다.  

* Model과 View는 각 application에 따라 그 구현이 달라지므로 Model과 View class를 상속받아 각각 구현해야 한다. 구현한 class들은 app_create에서 다음과 같이 생성하여 기본 뼈대 구조와 연결한다. 아래 예제는 실제 Transcoder Application 구현 예로서 3개의 서로 다른 View를 생성하여 연결하고 있다.

```{.c++}
static bool app_create(void *data)
{
	MultimediaApp *app = (MultimediaApp *)data;
	Model* model = (Model*)new TranscoderModel;
	std::vector<View*> views;
	views.push_back(new VideoListView);
	views.push_back(new InfoView);
	views.push_back(new OptionView);
	return app->HandlerAppCreate(model, views);
}
```

* MultimediaApp은 Singleton으로서, 각 View는 MultimediaApp을 통해서 Model을 얻을 수 있다. 또한 MOVE_NEXTVIEW, MOVE_PREVVIEW Macro를 제공하여 어디서든 View간 전환이 가능하도록 하였다.

```{.c++}
class MultimediaApp : public TemplateSingleton<MultimediaApp>
{
public:
	MultimediaApp();
	virtual ~MultimediaApp();
	//change view
	void MoveNextView();
	void MovePrevView();
	Model* GetModel();
        ...
};

#define MOVE_NEXTVIEW MultimediaApp::GetInstance()->MoveNextView()
#define MOVE_PREVVIEW MultimediaApp::GetInstance()->MovePrevView()
```



