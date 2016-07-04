# ![](https://download.tizen.org/misc/Tizen-Brand/01-Primary-Assets/Lockup/On-Light/01-RGB/Tizen-Lockup-On-Light-RGB.png) **Multimedia Native App 만들기 - 1. 3D Audio Manager**


1. [개발 환경 구축](#head0)
1. [C++ 을 사용하여 기본 App 구조 만들기](#head1)
1. [3D Audio Manager 기능 설계](#head2)
1. [OpenAL이란?](#head3)
1. Model 구현
1. View 구현
1. 빌드 및 실행


## <a name="head0"></a>개발 환경 구축
Tizen Native App을 개발하기 위해 가장 먼저 해야 할 일은 [Tizen SDK](https://developer.tizen.org/)를 download 받아 설치하여 개발 환경을 구축하는 것이다.

## <a name="head1"></a>C++ 을 사용하여 기본 App 구조 만들기
Tizen Native App을 만들기 위해 

## <a name="head2"></a>3D Audio Manager 기능 설계

## <a name="head3"></a>OpenAL이란?
<syntaxhighlight lang="cpp"> 
	resource_path += geticonpath();
	elm_image_file_set(m_object, resource_path.c_str(), NULL);
	if (evas_object_image_load_error_get(m_object) != EVAS_LOAD_ERROR_NONE)
	   return;
	evas_object_resize(m_object, m_size, m_size);
	evas_object_move(m_object, x - (m_size/2), y - (m_size/2));
	evas_object_pass_events_set(m_object, EINA_TRUE);
</syntaxhighlight>