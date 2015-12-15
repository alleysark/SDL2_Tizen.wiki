sdl이 제대로 동작하는지 테스트하기 위한 간단한 프로그램을 작성한다.

#### spec 파일 작성
예제 프로그램도 패키징하여 sdb를 통해 설치할 것이므로 적절한 spec파일을 작성해줘야한다. 전체적인 spec 파일은 아래와 같으며 예제에 따라 달라질 수 있는 부분은 주석을 통해 설명을 추가하였다.

	# 생성될 패키지명을 적어준다.
	Name:       sdl_test
	Version:    1.0
	Release:    1
	Summary:    SDL test app

	License:    GPL2
	URL:        http://undefined.com
	Source0:    %{name}-%{version}.tar.gz

	# 빌드시 필요한 패키지들을 모두 열거해준다.
	# 지금 이 spec파일은 SDL2 예제 프로그램을 위해 작성되고 있으므로
	# sdl2 패키지가 필요하다.
	BuildRequires: pkgconfig(sdl2)

	%description
	SDL Tizen test application

	%prep
	%setup -q

	%build
	make %{?_smp_mflags}

	%install
	make install DESTDIR=%{buildroot} PREFIX=%{_prefix}

	# 패키지 설치시 생성되는 파일들을 열거해준다.
	# 간단한 예제에서는 설치되는 파일명만 넣어주면 되며,
	# Make 시 만들어내는것과 동일한 파일명이어야한다.
	%files
	%{_bindir}/sdl_test

	%changelog
	* Wed Nov 4 2015 alleysark <alleysark@gmail.com>
	- Initial version

Tizen에 어떤 패키지가 설치되어있는지는 다음 명령어로 확인할 수 있다. sdb shell 안에서 꺽쇠는 제외하고 검색해보자.

	# rpm -qa | grep <찾으려는 라이브러리 키워드>


#### Makefile 작성
Makefile은 빌드하려는 프로그램에 따라 다양한 형태를 가지므로 자세히 다루지는 않겠다. 다만 RPM 패키징 시 점검해야할 사항만 간략하게만 써두겠다.

1. SDL의 include 경로를 지정해준다. 경로는 gbs scratchbox 내에 설치된 sdl의 포함파일 경로다.
2. 사용되는 라이브러리를 모두 링크해준다. 링크하는 라이브러리들은 spec 파일의 BuildReauires로 열거되어있어야한다.
3. 생성되는 프로그램 이름은 spec 파일의 %files에서 명시된 프로그램이름과 동일해아한다.

Simple SDL 예제에서는 아래와 같이 Makefile을 작성하였다.

	PREFIX ?= /usr/local
	CFLAGS+=-I/usr/include/SDL2 -D_REENTRANT
	LIBS+=-L/usr/lib -Wl,-rpath,/usr/lib -lSDL2 -lpthread

	PROJECT=sdl_test
	OBJS=sdl_test.o
	%.o: %.c
	    $(CC) -c -o $@ $< $(CFLAGS)

	$(PROJECT): $(OBJS)
	    $(CC) -o $@ $^ $(CFLAGS) $(LIBS)

	all: $(PROJECT)

	install: all
	    install -D $(PROJECT) $(DESTDIR)/$(PREFIX)/bin/$(PROJECT)

	clean:
	    $(RM) $(PROJECT) $(OBJS)


#### 빌드 및 테스트
git repository로 초기화 후 gbs 빌드하여 패키지를 만든다.

	$ git init
	$ git add .
	$ git commit -m 'init sdl simple test program'
	$ gbs build -A armv7l

빌드에 성공했다면 ~/GBS-ROOT/local/repos/mobile/armv7l/RPMS/ 경로에 rpm이 생성된다. sdb를 이용해 TM1에 넣고 설치한 뒤 실행해보자.

	$ sdb push ~/GBS-ROOT/local/repos/mobile/armv7l/RPMS/sdl_test-1.0-1.armv7l.rpm /tmp
	$ sdb root on
	$ sdb shell
		... on TM1
	# rpm -ivh --force /tmp/sdl_test-1.0-1.armv7l.rpm
	# /usr/bin/sdl_test

위 과정이 생각보다 귀찮으므로 모든 예제에 대해서 build.sh 스크립트파일을 작성해두었다. 실행시 rpm 패키징 및 sdb를 통한 설치와 실행을 한큐에 끝내준다.