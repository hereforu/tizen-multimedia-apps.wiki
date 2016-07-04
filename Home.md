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
/*
 * source.h
 *
 *  Created on: June 09, 2016
 *      Author: Hotak
 */

#ifndef SOURCE_H_
#define SOURCE_H_

#include <AL/al.h>
#include <AL/alc.h>

class Source
{
public:
	Source();
	~Source();

	void GenerateSource(ALuint buffer);
	void Play();
	void Destroy();
	ALuint GetSourceId();
protected:

private:
	ALuint m_source;
	ALfloat m_min_gain;
	ALfloat m_max_gain;
	ALfloat m_max_distance;
	ALfloat m_reference_distance;
};

#endif /* SOURCE_H_ */

</syntaxhighlight>