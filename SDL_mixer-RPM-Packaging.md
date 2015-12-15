게임에서 사운드는 굉장히 중요한 역할을 한다. 어쩌면 그래픽보다 중요할지도 모른다. SDL에서는 SDL_mixer라는 확장 라이브러리를 통해 사운드 플레이 및 다중채널 믹싱을 지원한다. 마리오의 청아한 배경음악을 듣기 위해 SDL_mixer를 패키징해보자.

#### SDL_mixer 소스 다운로드
[SDL mixer 페이지](https://www.libsdl.org/projects/SDL_mixer/)에서 소스를 받아 압축을 푼다.

	$ wget https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.0.tar.gz
	$ tar xvzf SDL2_mixer-2.0.0.tar.gz

#### spec 파일 수정
SDL mixer는 WAV, FLAC, MikMod MOD, Timidity MIDI, Ogg Vorbis 그리고 SMPEG MP3 포멧을 지원하게끔 만들어졌다. 하지만 이들 기능의 사용을 위해서는 연관된 라이브러리들을 모두 넣어줘야한다. SMC에서는 Ogg 포멧을 사용하므로 이와 관련된 라이브러리들을 필요 패키지 목록에 넣었다. 

	BuildRequires: SDL2-devel
	BuildRequires: libogg-devel
	BuildRequires: libvorbis-devel
	BuildRequires: autoconf
	BuildRequires: automake

TM1에 있는 libogg 및 libvorbis는 SDL mixer가 요구하는 버전에 못미치지만, 소리내는데 이상 없었다. 만약 최신버전의 libogg, libvorbis를 설치하고자 하거나 flac 라이브러리를 설치하려면 아래 OBS(Open build service)에서 찾아볼 수 있다. (테스트해보진 않았다.)

> https://build.tizen.org/project/show?project=Tizen%3AMobile

끝으로 %files의 %doc을 지워준 다음 %files devel의 내용중 include에 대한 부분을 아래와 같이 수정해준다.

	%{prefix}/include/*/*.h

#### 빌드
gbs 빌드를 위해 git repository로 초기화 한 후 빌드한다.

	$ git init
	$ git add .
	$ git commit -m 'init SDL2_mixer'
	$ gbs build -A armv7l --include-all

성공적으로 빌드가 됐다면 sdb를 통해 타이젠 기기에 넣고 설치해본다.

	$ sdb push ~/GBS-ROOT/local/repos/mobile/armv7l/RPMS/SDL2_mixer-2.0.0-1.armv7l.rpm /tmp
	$ sdb root on
	$ sdb shell
	
	# rpm -ivh --force /tmp/SDL2_mixer-2.0.0-1.armv7l.rpm


#### SDL build with audio 
SDL mixer를 사용하려면 SDL도 오디오를 사용하도록 세팅하여 빌드해줘야한다. TM1에는 PulseAudio가 있으므로 SDL의 spec파일에 이를 추가했다. PulseAudio 외에 alsa도 SDL이 지원하지만, 본인은 PulseAudio만 테스트해보았다.

	BuildRequires: pulseaudio
	BuildRequires: pulseaudio-libs
	BuildRequires: pulseaudio-libs-devel
	BuildRequires: pulseaudio-utils

이 내용을 SDL의 spec파일에 추가한 뒤 빌드하면 cmake시 PulseAudio를 잡아 관련 기능들이 활성화될 것이다.