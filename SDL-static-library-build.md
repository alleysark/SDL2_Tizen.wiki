> 이 문서는 SDL rpm 패키징 전 삽질의 부산물일 뿐이다. 따라서 우격다짐식 빌드가 많고, SDL의 모든 기능들이 제대로 동작할거라는 보장도 못한다. 보다 깔끔한 static library 빌드 및 사용을 위해 추가적인 연구가 필요하다.

-----

static library build는 gbs의 scratchbox안에서 하는게 좋다.
먼저 scratchbox안에서 작업할 수 있게 작업 공간을 만들어준 뒤 SDL2폴더를 넣어준다. gbs를 한번이라도 빌드했다면, scratchbox는 GBS-ROOT 아래 위치할것이다.

	~/GBS-ROOT/local/BUILD-ROOTS/scratch.armv7l.0/
	$ sudo mkdir ~/GBS-ROOT/local/BUILD-ROOTS/scratch.armv7l.0/opt/work
	$ sudo cp SDL2 ~/GBS-ROOT/local/BUILD-ROOTS/scratch.armv7l.0/opt/work/

이제 scratchbox로 들어가 SDL을 configuration하자. -r 옵션은 scratchbox 를 root권한으로 들어간다.

	# gbs chroot -r ~/GBS-ROOT/local/BUILD-ROOTS/scratch.armv7l.0/
	# cd /opt/work/SDL2
	# ./configure

이 글은 SDL의 static library빌드 및 사용에 초점을 두고 있다. 따라서 fPIC 옵션을 줘 컴파일해야 하는데, 무식하지만 Makefile을 직접 수정하여 플래그를 넣어주자. configure시 cflags 추가가 있을텐데... 잘 모르겠다.
(fPIC 옵션은 static library빌드에 무의미하다고 함. 그런데도 이 옵션을 넣지 않으면 실행이 되지 않는데, 이유는 아직 모르겠다.)

	$ sudo vi Makefile
	CFLAGS += -fPIC

이 후 다시 scratchbox에서 빌드를 마치자

	# make; make install

빌드를 마치면 scratchbox의 /usr/local/lib 안에 빌드된 라이브러리 파일들이 생성된다. root 소유/권한으로 생성되었으니, 권한 문제가 없도록 잘 확인하고 사용하자.

#### Tizen IDE에 static library 추가

Tizen IDE에서 기존 프로젝트에 SDL static library를 사용하기 위해서는 include 경로를 지정하고, static library인 .a 파일을 연결해줘야한다.

#### Include path 추가

	Project > Properties > C/C++ General > Paths and Symbols > Include 탭

여기서 SDL은 C 기반 프로젝트이므로, GNU C Language에 Add버튼을 눌러 SDL빌드시 생성된 include폴더의 경로를 지정해준다.

#### SDL library 추가 및 library search path 추가

IDE설정 전에, 앞서 빌드된 libSDL2.a 파일을 프로젝트의 lib폴더 아래 복사해둔다. 

	Project > Properties > C/C++ Build > Settings > Tool Settings 탭

그 후 tool settings 탭에서 라이브러리와 라이브러리 경로를 추가해준다.
C++ Linker의 Libraries (-l)에는, Add버튼을 통해 SDL을, Library search path (-L)에는 아까 추가한 libSDL2의 폴더를 지정한다.

#### SDL 예제 돌려보기

> http://lazyfoo.net/tutorials/SDL/index.php#Hello SDL

위 SDL 예제 리스트중 lesson 08을 실행해봄.
이미지로딩부분 지우고, c컴파일러에 맞게 몇몇 타입 및 헤더들 수정해주면 일단 돌아는간다.

#### Static library로 SDK에서 사용시 문제점
이러한 방식으로 모든게 잘 해결되면 좋겠지만, 안타깝게도 GLES 기능은 사용할수가 없다. 그 이유는 Tizen SDK에서 Evas를 통해 GL을 숨기고있기 때문이며, 따라서 SDL이 GL 컨텍스트를 제대로 잡아주지 못하기때문이다.

이를 근본적으로 해결하기 위해서는 SDL의 video 및 renderer 모듈이 Evas 오브젝트를 통해 동작하도록 소스를 수정해줘야한다. 즉, SDL을 Tizen을 위해 정상 포팅해줘야한다는 소리다.