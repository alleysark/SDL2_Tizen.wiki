SDL이 지원하는 이미지 로딩 포멧은 BMP 뿐이다. PNG나 JPEG등의 이미지 리소스를 사용하기 위해서는 확장된 라이브러리를 추가해야한다. SDL_image가 그것인데, SDL을 패키징한 것과 같이 SDL_image 라이브러리를 패키징해보자.

#### SDL_image 소스 다운로드
먼저 [SDL_image 페이지](https://www.libsdl.org/projects/SDL_image/)에서 SDL_image 2.0 소스를 다운받아 압축을 푼다.

	$ wget https://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.0.tar.gz
	$ tar xvzf SDL2_image-2.0.0.tar.gz

#### spec 파일 수정
SDL_image 역시 spec파일을 수정해줘야한다.
먼저 packaging 폴더를 만들어 소스에 포함된 SDL2_image.spec 파일을 복사한다.

	$ cd SDL2_image-2.0.0
	$ mkdir packaging
	$ cp SDL2_image.spec ./packaging/

그 후 spec 파일의 BuildRequires 중 libtiff-devel을 제외하고 주석을 풀어준다. (타이젠에는 기본적으로 libtiff-devel이 포함되어있지 않다.)

	$ vi packaging/SDL2)image.spec

	BuildRequires: SDL2-devel
	BuildRequires: libjpeg-devel
	BuildRequires: libpng-devel
	#BuildRequires: libtiff-devel

그리고 나서 마찬가지로 %files의 %doc을 지워준 다음 %files devel의 내용중 include에 대한 부분을 아래와 같이 수정해준다.

	%files devel
	%defattr(-,root,root)
	%{prefix}/lib/lib*.a
	%{prefix}/lib/lib*.la
	%{prefix}/lib/lib*.so
	%{prefix}/include/*/*.h    <- 이렇게 변경해준다. 원래는 %{prefix}/include/*
	%{prefix}/lib/pkgconfig/*.pc

#### 빌드
SDL2 빌드때와 같이 git repository로 초기화 해준 뒤 gbs build하면 된다.

	$ git init
	$ git add .
	$ git commit -m 'init SDL2_image'
	$ gbs build -A armv7l --include-all

빌드를 성공적으로 끝냈다면 sdb를 통해 타이젠 기기에 넣고 설치해본다.

	$ sdb push ~/GBS-ROOT/local/repos/mobile/armv7l/RPMS/SDL2_image-2.0.0-1.armv7l.rpm /tmp
	$ sdb root on
	$ sdb shell
	
	# rpm -ivh --force /tmp/SDL2_image-2.0.0-1.armv7l.rpm