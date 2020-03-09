코드 작성 과정 중 발생할 수 있는 문제들

=====

Q. 리눅스에서 코드를 실행했을 때 빌드된 환경이 실행되지 않는 경우 

A. "chmod -R 775 *.x86_64" 명령을 통해 빌드된 환경 파일에 권한을 부여하고 실행해주세요

=====

Q. Unity의 프로젝트뷰에서 마우스 오른쪽을 클릭했을 때 Create에서 ML agent가 나오지 않는 경우

A. Agent 혹은 Academy 스크립트를 프리팹에 적용하셨는지 확인해보시고, Compile Error가 나지 않았는지 확인해주세요

=====

Q. `import tensorflow`에서 `numpy.core.multiarray failed to import` 에러 시

A. `pip install --upgrade numpy` 를 통해 numpy를 최신버전으로 업데이트 해주세요

=====

Q. LINUX 운영체제에서 텐서보드에 값이 올라가지 않는 경우 

A. 아래 그림과 같이 코드 내부 `Write_Summary` 함수 가장 마지막에 `self.Summary.flush()` 코드를 넣어주세요! 

![](https://github.com/reinforcement-learning-kr/Unity_ML_Agents/blob/master/images/trouble_shooting/01.png)
=====