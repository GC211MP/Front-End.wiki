# Before actual programming
2021/03/15 : 주제 회의

2021/03/17 : 2차 주제 회의

2021/03/21: Proposal 준비, 기획

2021/03/29: 기획 구체화, 세부적 역할 분담
***

# Front End coding Start
2021/04/01: Add empty layout, activities

2021/04/08: Add some views on main, home, running
 - Write tutorial, stage 1 stories

2021/04/09: tts test (google default tts)
 - tts voice can be changed in setting on actual device

2021/04/10: Effect can be followed by time change
 - https://stackoverflow.com/questions/54345891/play-a-wav-file-and-then-android-text-to-speech-in-a-loop
   MediaPlayer must be come after tts -> Have to check tts is over

2021/04/11: Made raw folder, to hold media

2021/04/13: Add tts listener(UtteranceProgressListener)
 - UtterenceID is for each string of tts
 - https://blog.daum.net/andro_java/198

2021/04/13: Theme의 color 변경, Remove title bar(not full screen), 하단 메뉴바의 버튼 (요원정보, 홈, 커뮤니티) Onclick에 intent activity 추가

2021/04/17: Add font generator code

2021/04/24: TTS play 자동화.. 실패한 걸로 판명..

2021/04/27: Input all stage scripts in stringXML

2021/04/27: Made ranking view

2021/05/01: ADD some bgm 후보

2021/05/01: Add TTS(Korean) download 권유


***
### TO DO LIST
- menubar 눌렀을때 acitivity 중첩 없애기 (1. fragment를 쓴다, 2. activity interaction 머시기를 찾아놓는다)
- bgm 적용 (0/5)
- TTS toast 안내 후 세팅하라고 intent 쓰기

- 음원 파일 압축 (용량 줄이기 위함, 음원 전부 다운로드 후 한번에 처리할 예정)
- story 적용 (0/5)
- 화면 중앙 정렬 해주기
