### Check List  
> 1. Python  
> 2. VSCode  
> 3. Anaconda # 하나의 컴퓨터에서 다양한 파이썬 프로젝트를 관리하기 위한 가상환경 구축 가능
>             # 머신러닝이나 데이터 분석 등에 사용하는 여러가지 패키지가 기본적으로 포함
> 4. PyQt5    # 파이썬을 위한 GUI 라이브러리  #C++
> 5. VSCode 와 Anaconda 연동  


***


### I. Intall Anaconda  
> step 1. download anaconda (https://www.anaconda.com)  
> step 2. `conda --version`  # 아나콘다 버전 확인  
> step 3. `conda update conda`  # 아나콘다 최신버전 업데이트
>
> step 4. `conda info --envs`  # 가상환경 목록 및 사용중인 가상환경 확인  
> step 5. `python --version`  # 파이썬 버전 확인  
> step 6. `conda create --name "가상환경이름" python="파이썬버젼"`  # 새 가상환경 생성  
>         (ex. conda create --name GUI_python python=3.9.7)  
> step 7. `conda activate "가상환경이름"`  # 가상환경 활성화  
> step 8. `conda info --evns`  # 가상환경 생성 및 활성화 확인  

### II. 아나콘다 가상환경 삭제
> step 1. `conda deactivate`  # 가상환경 비활성화 (필수!)  
> step 2. `conda remove --name "가상환경이름"`  # 가상환경 삭제  

*[ref] : https://aoc55.tistory.com/7  


***


### III. Install PyQt5  
> step 1. Open cmd(win) or terminal(mac)  
> step 2. `pip install PyQt5`  # PyQt5 라이브러리 설치  
> step 3. `pip install pyqt5-tools`  # QT개발 응용 툴 설치  

*[ref] https://jeongbang.tistory.com/m/3  


***


### IV. VSCode 에서 Anaconda 연동  
> step 1. ctl + shift + p (또는, cmd + shift + p) 클릭 후, `Python:Select Interperter` 선택  
> step 2. 생성한 환경 선택  
>        (ex. `Python 3.9.7 ('GUI_python') Conda`)

*[ref] https://mylogcenter.tistory.com/7  
