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


## AudioRoom

3D Audio Manager 어플리케이션의 기본 화면은 다음과 같다
![](https://cloud.githubusercontent.com/assets/11785361/16574871/6ede12e4-42be-11e6-8108-606364e2fc1d.PNG)


