SDL의 소스를 수정하여 Tizen에 맞게 포팅하는건 작업량이 너무 많다. 정상적인 방법은 아니지만, SDL 및 SDL 어플리케이션을 패키징하여 타이젠 기기에 넣어보자.

타이젠 플랫폼 앱 빌드는 아래 글을 참고하여 진행했다.

> http://www.keypressure.com/blog/tizen-emulator-platform-app/

#### SDL spec파일
gbs는 빌드시 packaging폴더 내 spec파일을 참조하여 빌드를 진행한다. 먼저 packaging 폴더를 만들어 SDL2.spec 파일을 복사해주자.

	$ mkdir packaging
	$ cp SDL2.spec ./packaging/SDL2.spec

그리고 packaging의 spec파일을 조금 수정해줘야한다. 먼저 build requires를 명시해준다. 안하면 scratchbox 내의 필요 없는 패키지들을 configure시 지워버린다. 필수적인 것은 X11과 OpenGLES 관련 패키지지만, 혹시몰라 다른것도 넣어뒀다. %description 위에 다음 내용을 넣어주자.

	$ vi ./packaging/SDL2.spec

	Requires(post): /sbin/ldconfig
	Requires(postun): /sbin/ldconfig
	BuildRequires:  pkgconfig(xrender)
	BuildRequires:  pkgconfig(x11)
	BuildRequires:  pkgconfig(xext)
	BuildRequires:  pkgconfig(libpng)
	BuildRequires:  pkgconfig(libxml-2.0)
	BuildRequires:  pkgconfig(pixman-1)
	BuildRequires:  pkgconfig(freetype2)
	BuildRequires:  pkgconfig(fontconfig)
	BuildRequires:  pkgconfig(glib-2.0)
	BuildRequires:  pkgconfig(sm)
	BuildRequires:  pkgconfig(xt)
	BuildRequires:  pkgconfig(xcb)
	BuildRequires:  pkgconfig(xcb-render)
	BuildRequires:  pkgconfig(xcb-shm)
	BuildRequires:  pkgconfig(opengl-es-20)
	BuildRequires:  binutils-devel
	BuildRequires:  which
	BuildRequires:  autoconf

	%description
	...

다음으로 %doc 부분이 GBS 빌드시 에러를 내므로 지워준다.

	%files
	%{__defattr}
	#%doc README-SDL.txt COPYING.txt CREDITS.txt BUGS.txt  <- 이곳과
	%{_libdir}/lib*.%{__soext}.*
	
	%files devel
	%{__defattr}
	#%doc README README-SDL.txt COPYING CREDITS BUGS WhatsNew  <- 이곳을 주석처리했다.


#### 빌드
spec 파일을 수정했다면 빌드가 제대로 될것이다. --include-all 옵션은 repo. 수정사항을 커밋하지않아도 모두 포함(반영)하도록 강제한다.

	$ gbs build -A armv7l --include-all

빌드가 제대로 되었는지 확인해보자. 빌드 로그파일을 열고 X와 OpenGL ES에 대한 체크가 yes로 되어있는지 확인하면 된다.

	$ vi ~/GBS-ROOT/local/repos/mobile/armv7l/logs/success/SDL2/log.txt

	[   16s] checking for X... libraries , headers
	...
	[   17s] checking for X11/extensions/Xext.h... yes
	[   17s] -- dynamic libX11 -> libX11.so.6
	[   17s] -- dynamic libX11ext -> libXext.so.6
	...
	[   17s] checking for EGL support... yes
	[   17s] checking for OpenGL ES v1 headers... yes
	[   17s] checking for OpenGL ES v2 headers... yes

그 후 sdb를 사용하여 패키지를 연결된 Tizen 기기에 넣고 설치해본다.

	$ sdb push ~/GBS-ROOT/local/repos/mobile/armv7l/RPMS/SDL2-2.0.3-1.armv7l.rpm /tmp
	$ sdb root on
	$ sdb shell
	
	# rpm -ivh --force /tmp/SDL2-2.0.3-1.armv7l.rpm
