이 프로젝트는 [SDL](https://www.libsdl.org)을 Tizen TM1 기기에서 동작할 수 있도록 RPM 패키징하는것에 초점을 맞추고있다.
SDL 뿐 아니라 확장 라이브러리인 [SDL_image](https://github.com/alleysark/SDL2_image_Tizen), [SDL_mixer](https://github.com/alleysark/SDL2_mixer_Tizen), [SDL_ttf](https://github.com/alleysark/SDL2_ttf_Tizen) 또한 Tizen을 타겟으로 패키징하였다.

이곳에서는 패키징을 위한 빌드 환경설정 및 spec파일 수정사항, 그리고 빌드 및 테스트에 대한 내용을 다룬다.

작업은 Ubuntu 14.04에서 Tizen TM1을 타겟으로 수행되었다.

## 목록
* [빌드 환경설정](https://github.com/alleysark/SDL2_Tizen/wiki/%EB%B9%8C%EB%93%9C-%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95)
* [SDL RPM packaging](https://github.com/alleysark/SDL2_Tizen/wiki/SDL-RPM-packaging)
* [Simple SDL 예제](https://github.com/alleysark/SDL2_Tizen/wiki/Simple-SDL-%EC%98%88%EC%A0%9C)
* [SDL_image](https://github.com/alleysark/SDL2_Tizen/wiki/SDL_image-RPM-Packaging)
* [SDL_mixer](https://github.com/alleysark/SDL2_Tizen/wiki/SDL_mixer-RPM-Packaging)
* [SDL_ttf](https://github.com/alleysark/SDL2_Tizen/wiki/SDL_ttf-RPM-Packaging)
* [Static library 빌드 및 사용](https://github.com/alleysark/SDL2_Tizen/wiki/SDL-static-library-build)

----------

## SDL2 Tizen을 사용한 프로젝트
기존 SDL 라이브러리를 사용해 제작된 두 프로젝트를 Tizen TM1에 포팅하였다. SMC의 경우 SDL2 외에도 CEGUI 라이브러리가 사용되었다. 

* [Secret Maryo Chronicles](https://bitbucket.org/grayish/smc-tizen/wiki/Home)
    * [CEGUI 0.8.4 for Tizen](https://github.com/rubric4b/cegui-0.8.4-tizen)
* [Astro Menace](https://bitbucket.org/alleysark/astromenace_tizen/wiki/Home)

----------
## SDL RPM Packaging시 장단점
SDL을 GBS를 이용하여 패키징하는것은 SDL을 EFL에 맞춰 타이젠용으로 포팅하는것과 분명한 차이가 있으며, 정상적인 포팅 과정이라 하긴 힘들다. 이런식으로 SDL 어플리케이션을 만들 시 다음과 같은 문제점이 있다.

- Task management를 받을 수 없다.
- 타이젠 SDK로 개발할 수 없으므로 타이젠 개발 원칙에서 벗어나며, 앱 패키징이 불가능하다.

그렇다곤 해도 이를 통해 얻을 수 있는 이점 또한 분명하므로 충분히 의미 있는 작업이라 생각된다.

- SDL이 타이젠을 지원하지 않은 현 시점에서 가장 빠르게 타이젠용 SDL 어플리케이션을 테스트할 수 있는 방법이다.
- 추 후 SDL이 타이젠에 정상 포팅 되어도 어플리케이션의 수정은 거의 필요치 않으므로 SDL 어플리케이션의 Tizen 포팅을 위한 근간이 될 수 있다.

----------

## Tips
### RPM spec 파일 수정
GBS로 빌드하기 위해선 rpm spec파일을 적절히 수정해줘야함. spec파일에 대한 설명은 아래 포스팅을 참고하였다.

> http://sfeg.tistory.com/242

#### SDB for Z1
Z1은 SDB를 이용한 rpm 설치가 안되는듯. sdb root on시 permission denied가 뜸.

#### Virtualbox 에서 타이젠 개발
- VirtualBox extension을 설치해야 USB 2.0 을 잡을 수 있다.
- VirtualBox 설정 > USB > USB 2.0으로 잡아줘야함
- USB 3.0포트로 연결시 제대로 못잡을 수 있다.