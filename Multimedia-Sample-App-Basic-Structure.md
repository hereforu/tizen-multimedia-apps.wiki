1. [Tizen Native Application Project **Basic UI** template](#basic_ui)
1. [Making Model-View Struct ](#skeleton)

## <a name="basic_ui"></a>Tizen Native Application Project **Basic UI** template
<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/basic_ui.png" width="500">



When first preparing to write a Tizen Native Application, select Basic UI Template at Tizen IDE. Then the following codes are provided in the first screen.

```{.c++}
typedef struct appdata {
	Evas_Object *win;
	Evas_Object *conform;
	Evas_Object *label;
} appdata_s;
```
System Event Handling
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
Window Creation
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

System event handler registration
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
The initial code consists of a module that handles system events by the developed application and a module that creates windows and labels.
Below we provide a common code used in the three sample apps.

The common code has been designed with the following considerations:
* Minimal change to initial code
* Written in C++ for productive development environment
* Each app has multiple views (pages). Approach to navigation follows the same policy.  

## <a name="skeleton"></a>Model-View Struct Creation
<p align="center">
<img src="https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/app_basic_structure2.png" width="400">
</p>
The common code has a simple structure as shown above. The design of each page is handled by [View](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/view.h), and the data rendered in each View is managed and accessed through [Model](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/model.h). [Frame](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/frame.h) is responsible for navigation between the App Window each View. [MultimediaApp](https://github.com/hereforu/tizen-multimedia-apps/blob/master/transcoder/inc/common/multimediaapp.h) is responsible for managing each object and handling system events.  

* Each application has its own Model and View, so  Model and View class have to be inherited in each application. The implemented classes in each application are made as shown below in order to be attached to the basic structure. In the following Transcoder Application example, three different Views have been created and connected.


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

* MultiediaApp is a singleton, and each View provides a Model through MultimediaApp. By providing MOVE_NEXTVIEW, MOVE_PREVVIEW Macro, View switching is enabled at any time.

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



