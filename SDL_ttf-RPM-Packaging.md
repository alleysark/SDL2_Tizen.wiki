게임 어플리케이션 제작시 폰트 렌더링은 자주 사용되는 기능인데 SDL은 이를 지원하지 않는다. 대신 SDL_ttf라는 확장 라이브러리 형태로 폰트 렌더링을 할 수 있다. SDL_ttf의 패키징은 SDL_image의 패키징 과정과 거의 동일하므로 SDL_image를 잘 패키징 했다면 어렵지 않게 SDL_ttf도 패키징 할 수 있을것이다.

#### SDL_ttf 소스 다운로드
[SDL_ttf 페이지](https://www.libsdl.org/projects/SDL_ttf/)에서 소스를 받아 압축을 푼다.

	$ wget https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.12.tar.gz
	$ tar xvzf SDL2_ttf-2.0.12.tar.gz

#### spec 파일 수정
spec 파일의 수정사항은 SDL_image와 크게 다르지 않다. 먼저 필요한 패키지 목록을 작성해준다. 

	BuildRequires: SDL2-devel
	BuildRequires: freetype-devel

%files의 %doc을 지워준 다음 %files devel의 내용중 include에 대한 부분을 아래와 같이 수정해준다.

	%{prefix}/include/*/*.h

#### 빌드
이제는 gbs 빌드가 익숙할것이다. git repository로 초기화 한 후 빌드를하자.

	$ git init
	$ git add .
	$ git commit -m 'init SDL2_ttf'
	$ gbs build -A armv7l --include-all

빌드를 성공적으로 끝냈다면 sdb를 통해 타이젠 기기에 넣고 설치해본다.

	$ sdb push ~/GBS-ROOT/local/repos/mobile/armv7l/RPMS/SDL2_ttf-2.0.12-1.armv7l.rpm /tmp
	$ sdb root on
	$ sdb shell
	
	# rpm -ivh --force /tmp/SDL2_ttf-2.0.12-1.armv7l.rpm