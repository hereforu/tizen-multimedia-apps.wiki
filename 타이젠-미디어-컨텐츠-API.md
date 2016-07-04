# **타이젠 미디어 컨텐츠 API 시작하기**

글쓴이: 이승빈(mercileesb@sogang.ac.kr)

이 문서는 [타이젠 공식 페이지](https://developer.tizen.org/) 내용을 바탕으로 만들어졌습니다.

***

## 소개
***
미디어 컨텐츠 API(Media Content API)는 타이젠 컨텐츠 서비스를 위한 기능들을 제공한다.  
Media items(이미지, 오디오 그리고 비디오)에 대한 정보들을 Content Database에서 관리하고, Database를 다루는 기능들을 제공한다.  

우리가 작성한 [Tizen Multimedia Native App](https://github.com/hereforu/tizen-multimedia-apps)에서 기본적으로 사용된다.

<blockquote>자세한 설명은 [타이젠 API Reference](https://developer.tizen.org/dev-guide/2.3.1/org.tizen.native.mobile.apireference/group__CAPI__MEDIA__CONTENT__MODULE.html)에서 다룬다.</blockquote>


***
## Pre-requisites
`
<privileges>
   <!--To insert content-->
   <privilege>http://tizen.org/privilege/content.write</privilege>
   <!--To access a storage to insert content-->
   <privilege>http://tizen.org/privilege/mediastorage</privilege>
</privileges>
`