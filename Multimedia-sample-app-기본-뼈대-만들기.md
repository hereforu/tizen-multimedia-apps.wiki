1. [Tizen Native Application Project **Basic UI** template](https://github.com/hereforu/tizen-multimedia-apps/wiki/Multimedia-sample-app-기본-뼈대-만들기#basic_ui)
1. [Model-View 구조로 변경](https://github.com/hereforu/tizen-multimedia-apps/wiki/Multimedia-sample-app-기본-뼈대-만들기#skeleton)

## <a name="basic_ui"></a>Tizen Native Application Project **Basic UI** template
![basic ui 생성 화면](https://github.com/hereforu/tizen-multimedia-apps/blob/master/Wiki%20Images/basic_ui.png)
Tizen Native Application을 만들기 위해 Tizen IDE에서 Basic UI Template을 선택하면 아래와 같은 기본 코드가 생성된다.

`typedef struct appdata {`
	`Evas_Object *win;`
	`Evas_Object *conform;`
	`Evas_Object *label;`
`} appdata_s;`

`static void`
`win_delete_request_cb(void *data, Evas_Object *obj, void *event_info)`
`{`
	`ui_app_exit();`
`}`

`static void`
`win_back_cb(void *data, Evas_Object *obj, void *event_info)`
`{`
	`appdata_s *ad = data;`
	`/* Let window go to hide state. */`
	`elm_win_lower(ad->win);`
`}`
`...`
`int`
`main(int argc, char *argv[])`
`{`
	`appdata_s ad = {0,};`
	`int ret = 0;`

	`ui_app_lifecycle_callback_s event_callback = {0,};`
	`app_event_handler_h handlers[5] = {NULL, };`

	`event_callback.create = app_create;`
	`event_callback.terminate = app_terminate;`
	`event_callback.pause = app_pause;`
	`event_callback.resume = app_resume;`
	`event_callback.app_control = app_control;`

	`ui_app_add_event_handler(&handlers[APP_EVENT_LOW_BATTERY], APP_EVENT_LOW_BATTERY, ui_app_low_battery, &ad);`
	`ui_app_add_event_handler(&handlers[APP_EVENT_LOW_MEMORY], APP_EVENT_LOW_MEMORY, ui_app_low_memory, &ad);`
	`ui_app_add_event_handler(&handlers[APP_EVENT_DEVICE_ORIENTATION_CHANGED], APP_EVENT_DEVICE_ORIENTATION_CHANGED, ui_app_orient_changed, &ad);`
	`ui_app_add_event_handler(&handlers[APP_EVENT_LANGUAGE_CHANGED], APP_EVENT_LANGUAGE_CHANGED, ui_app_lang_changed, &ad);`
	`ui_app_add_event_handler(&handlers[APP_EVENT_REGION_FORMAT_CHANGED], APP_EVENT_REGION_FORMAT_CHANGED, ui_app_region_changed, &ad);`

	`ret = ui_app_main(argc, argv, &event_callback, &ad);`
	`if (ret != APP_ERROR_NONE) {`
		`dlog_print(DLOG_ERROR, LOG_TAG, "app_main() is failed. err = %d", ret);`
	`}`

	`return ret;`
`}`

## <a name="skeleton"></a>Model-View 구조로 변경
